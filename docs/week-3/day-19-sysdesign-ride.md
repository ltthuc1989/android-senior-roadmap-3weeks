# Day 19 — System Design: Ride-hailing + Payment Flow

> **Thời lượng:** 10h | **Mục tiêu:** 2 case design, 60p mỗi case + 30p follow-up.
> 🌙 **Nightly English block 21:00-21:30:** nhắc lại — xem [Day 15](day-15-dsa-array.md#-nightly-english-block-2100-2130--v2-fix-h12).

---

## Case 1: Ride-hailing (Uber/Grab Car)

### Requirements
- Passenger: book ride, see driver location real-time, cancel
- Driver: receive request, accept/decline, navigate
- Pricing: fare estimate, surge
- Payment: cashless + cash
- Scale: 100K concurrent rides, VN+SEA

### API
```
// Passenger
POST /rides/estimate      → { fare, eta, availableTypes }
POST /rides               → Ride (created, matching)
GET  /rides/{id}          → Ride state
POST /rides/{id}/cancel   → Result

// Driver
POST /driver/online       → Register, start location stream
POST /driver/offer/accept → Accept matched request
POST /driver/offer/decline → Decline

// Real-time (WebSocket per user)
Passenger WS: { driver.location, ride.state }
Driver WS: { ride.offer, ride.canceled }
```

### Client architecture (Passenger)
```
Map screen (Compose + Google Maps):
  - Observe passenger WS → driver location
  - Smooth-animate pin (interpolate between updates)
  - Fallback: HTTP polling every 5s if WS down

Location streaming (Driver):
  - FusedLocationProviderClient, 1s interval when online
  - ForegroundService with type=location
  - Batch updates: send every 3s or on movement > 10m
  - Reduce frequency when stationary (battery)
```

### Scale: location streaming
- Driver → gateway: 1 update/3s → 300K msg/s cho 100K active drivers
- Use geohash sharding (level 5 ≈ 4.9km × 4.9km cell)
- Passenger subscribe only drivers in nearby geohashes
- Server broadcast to matching passenger only

### Matching
- Server side: for request → find top 10 drivers by distance + rating
- Offer in waves (1 driver at a time, 10s timeout, next if decline)
- Avoid dog-pile: if accepted, cancel other offers

### Trade-offs
- Push location every 1s vs 3s: battery vs smoothness → animate between with interpolation
- Polling vs WebSocket: WS win latency, costly backend infra
- Cache geohash per cell for passenger (reduce lookups)

---

## Case 2: Payment Flow (GrabPay)

### Requirements
- QR code payment (static merchant, dynamic order)
- Wallet top-up (bank, card)
- P2P transfer
- Transaction history
- Biometric confirmation
- Receipt PDF

### Non-functional
- **Idempotency** — never double-charge
- **Latency:** <2s payment complete
- **Security:** PCI-DSS, tokenization
- **Availability:** 99.99%

### Payment flow
```
User scan QR → parse merchantId + orderId
  ↓
GET /merchants/{id}/order/{orderId} → amount, metadata
  ↓
Confirm screen → show amount, biometric prompt
  ↓
Biometric success → unlock payment key
  ↓
POST /payments
  Header: Idempotency-Key: UUID (client-generated)
  Body: { orderId, amount, source: walletId, biometricToken }
  ↓
Server:
  1. Check idempotency key → if duplicate, return cached result
  2. Validate biometric token (from Play Integrity)
  3. Lock wallet, debit, credit merchant, atomic transaction
  4. Return payment result with receipt
  ↓
Client: show success screen, PDF receipt link
```

### Idempotency
Critical: user tap "pay" twice, network retry — only ONE charge.

```kotlin
class PaymentRepository @Inject constructor() {
    suspend fun pay(order: Order): PaymentResult {
        val idempotencyKey = UUID.randomUUID().toString()
        // Store in Room so retry uses same key across process restart
        pendingDao.insert(PendingPayment(idempotencyKey, order))

        try {
            val result = api.pay(idempotencyKey, order)
            pendingDao.delete(idempotencyKey)
            return result
        } catch (e: IOException) {
            // Will retry with SAME key, safe
            throw e
        }
    }
}
```

### Client architecture
```
Compose Payment screen
  ↓
PaymentViewModel: state = Idle | Processing | Success | Failed
  ↓
PaymentUseCase: biometric → wallet check → API call
  ↓
PaymentRepository:
  - Local: pendingPayment Room table (resumable)
  - Remote: payment API
  - Biometric: Android BiometricPrompt
  - Wallet: PaymentApi + Encrypted local wallet state
```

### Security
- Payment key in Keystore, biometric-bound
- Cert pinning for payment API
- Play Integrity token per request
- Receipt signature verified client-side
- Logs scrubbed of PAN/CVV

### Scale
- Payment: thousands of TPS at peak (lunch rush)
- Database: strongly consistent (not eventual), sacrifice latency
- Retry queue: WorkManager for failed sync (e.g., history fetch)

### Edge cases
1. User tap pay, network drop, connection comes back → retry with same idempotency
2. Server success, client never got response → periodic sync job queries result
3. Insufficient balance → fail fast, don't lock wallet
4. Fraud detection: flag suspicious → manual review

---

## 📝 Practice

### 60p Case 1 solo
Timer, trình bày từ scratch, vẽ

### 60p Case 2 solo
Record voice, review

### 30p follow-up (random)
- "Design surge pricing"
- "Design refund flow"
- "What if wallet corrupts on-device?"
- "How to handle offline payment"
- "Multi-country regulatory (data residency)"

## ✅ Checkpoint

- [ ] 2 cases, 60p mỗi, không nhìn doc
- [ ] Explain idempotency articulate
- [ ] Explain geohash sharding

## 🔗 Resources

- [Uber engineering blog](https://eng.uber.com)
- [Stripe idempotency](https://stripe.com/docs/api/idempotent_requests)
- [Geohash explained](https://en.wikipedia.org/wiki/Geohash)
