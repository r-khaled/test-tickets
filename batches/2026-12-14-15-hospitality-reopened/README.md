# Hospitality QA — Reopened Tickets | 14–15 December 2026

Four existing Jira tickets were reopened in the QA session: three Guest Journey / Front Office follow-ups and one Allotment business question. All four were **To Do** in the Jira snapshot. Allotment was updated on 14 December; the other triage was recorded after midnight Cairo time on 15 December. Reopened does not mean a new defect was filed or the whole journey failed.

## [KAFUI-773](https://amerhashima.atlassian.net/browse/KAFUI-773) — Stay Movements: old and new values

- **Screen:** Hospitality → Front Office → Stays → Stay details → Stay Movements.
- **Expected:** A successful Room Change, Upgrade or Downgrade records the old and new rooms; Extend records the old and new departure dates. A failed action must not add a movement. Manual OTHER is a note and must not change the stay or folio.
- **Observed / why reopened:** Old/New Values were visible for Extend, but were not displayed for the room movements in the QA pass. This is about history visibility, not whether the room action itself completed.
- **Next QA:** Use a controlled in-house test stay, execute each action independently, and compare the journal row with the actual previous/current assignments. Verify one row per successful action and verify an adjustment only when a permitted amount impact is supplied.
- **بالعربي:** الـExtend بيعرض القيم القديمة والجديدة، لكن حركات تغيير الغرفة والترقية والتخفيض ما عرضتهاش في الجولة دي. نعيد الاختبار ونطابق السجل مع تخصيص الغرفة قبل وبعد كل حركة.

## [KAFUI-774](https://amerhashima.atlassian.net/browse/KAFUI-774) — Room Change / Upgrade / Downgrade eligibility

- **Screen:** Hospitality → Front Office → Stays → Stay actions → Room Change / Upgrade / Downgrade.
- **Current behavior:** The developer confirmed that these actions check an in-house stay, valid current assignment and eligible available target room, but do not rank room types; the action labels affect movement/assignment classification.
- **Why reopened:** The business rule for what counts as an upgrade or downgrade still needs agreement. A season or rate-plan price is not by itself proof of the room-type rank. This is an open decision, not a claim that an agreed ranking is already enforced.
- **Next QA:** Once the owner approves the type ordering, exercise higher, equivalent and lower types against each permitted action. Check UI and server results agree, the old assignment closes, the new one opens, and any authorized financial effect is recorded once.
- **بالعربي:** النقل والترقية والتخفيض موجودين، لكن مفيش ترتيب لأنواع الغرف بيتفرض حاليًا. المطلوب اعتماد الترتيب واختبار الأهلية، التخصيص، والسجل بعد القرار.

## [KAFUI-784](https://amerhashima.atlassian.net/browse/KAFUI-784) — Deposit reconciliation across reservation and folio

- **Screens:** Hospitality → Reservations → Reservation Details / Collect Money / Booking Account; Front Office → Folios → Transactions / Receipts.
- **Verified QA fixture reference:** `RSV-001160`, room `208`, Non-Refundable Offer, EGP 6,900 required deposit. This identifies the original QA reproduction; it is not a claim that this historical reservation should be reused or that its final ledger was reconciled.
- **Expected:** Reconcile the required and paid deposit with completed deposit applications and applicable refunds. A standard PAYMENT is not a deposit application. Check-in rejects an unmet required deposit. The reservation's outstanding amount and the signed folio balance must be labelled distinctly.
- **Observed / why reopened:** Pre-arrival collection was available and the incomplete-deposit check-in gate behaved as expected in the QA pass (tracked separately by KAFUI-782). Receipt, transaction and balance reconciliation was not accepted end-to-end, so 784 was reopened rather than treating the entire flow as passed.
- **Next QA:** With a valid test reservation, compare the booking account, receipt and folio before/after partial and full collection and applicable posting/night audit. Record the transaction type and balances. Keep printed receipt and confirmation regressions separate (KAFUI-831 and KAFUI-825).
- **بالعربي:** التحصيل قبل الوصول ظهر، ومنع الـCheck-in مع العربون الناقص اشتغل. لسه محتاجين نطابق السند والحركة والعربون والمتبقي من الحجز مع رصيد الفوليو المحاسبي قبل وبعد الترحيل.

## [KAFUI-787](https://amerhashima.atlassian.net/browse/KAFUI-787) — Two priced offers without duplicating allocation

- **Screen:** Hospitality → Setup → Allotment Contracts → Sales → Hotel-to-Hotel → allocation and pricing lines.
- **QA scenario:** Same Triple Standard room type and same nights. Offer A is cheaper, priced Per Bed. Offer B is priced Per Person and includes additional amenities. Both should be representable, if supported, without reserving or selling the same capacity twice.
- **Current behavior / why reopened:** The validator rejects two contract rows of the same unit type on the same night even when the pricing basis differs. That explains the rejection, but does not answer whether two commercial offers can use one shared quota and consumption ledger, separate non-overlapping quotas, or separate rate plans.
- **Next QA:** Confirm the supported design or classify it as an enhancement. If a supported setup is provided, verify the two prices, then consume inventory through one offer and check remaining availability before trying the second. Do not treat a duplicated row or an accounting posting as an accepted workaround.
- **بالعربي:** المطلوب باقتين مختلفتين لنفس نوع الغرفة والليالي، مش مضاعفة المخزون. المنع الحالي مفهوم؛ المفتوح هو طريقة تمثيل الباقتين بخصم الحصة مرة واحدة.

No guest identity or production booking data is included. The broader QA report also contains new and comment-only items; those are outside this reopened batch.
