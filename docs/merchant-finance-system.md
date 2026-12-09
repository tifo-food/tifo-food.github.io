# TIFO Merchant Wallet, Offers & Weekly Settlement

Status: implementation specification on `feature/merchant-wallet-offers`. This document does not change the production website or process real payments.

## Confirmed business rules

- TIFO platform commission is 20% of eligible delivered food-order sales.
- Merchant-funded offer discounts are charged to that merchant and shown as separate ledger entries.
- TIFO-funded campaigns are paid from TIFO's marketing budget and must not be charged to a merchant.
- Joint campaigns require an explicit, recorded funding split before activation.
- Merchant sees only their own net balance, transaction history, deductions and payout history.
- Merchant never sees customer phone numbers.
- TIFO Admin has cross-shop financial visibility and controls approvals, adjustments and payout status.
- Settlement is weekly (every 7 days), paid by TIFO to the merchant's verified payout account.
- Merchant-created offers require Admin approval. TIFO-generated shop-specific offers may auto-activate only inside Admin-configured budget, discount, eligibility and frequency limits.
- Every deduction, reversal, approval and payout must be auditable and idempotent.

## Financial calculation

For each eligible delivered food order:

1. Determine the commissionable food subtotal using a single canonical order field; exclude delivery fees, taxes, tips and refunded/cancelled amounts unless TIFO explicitly defines otherwise.
2. Calculate TIFO commission at 20%.
3. Apply the merchant-funded offer share as a separate deduction.
4. Record any refund/reversal as a separate compensating ledger entry; never edit or delete a posted transaction.
5. Net merchant payable = eligible merchant sales - TIFO commission - merchant-funded discounts - other explicitly agreed deductions + credits/reversals.

Do not reduce the 20% commission to fund an offer. Any exception must be an explicit Admin-approved commission override recorded separately; default remains 20%.

## Firestore data model (proposed)

- `merchantWallets/{merchantUid}`: cached balance summary only; fields include `merchantUid`, `currency: "INR"`, `availableBalancePaise`, `pendingSettlementPaise`, `lifetimeSalesPaise`, `lifetimeCommissionPaise`, `updatedAt`.
- `merchantWalletTransactions/{transactionId}`: append-only ledger entry; `merchantUid`, `orderId`, `type` (sale_credit, commission_debit, offer_debit, refund_credit, adjustment, payout_debit), `amountPaise` (signed integer), `description`, `campaignId`, `settlementId`, `idempotencyKey`, `createdAt`, `createdBy`.
- `merchantOffers/{offerId}`: `merchantUid`, `createdByType` (tifo|merchant), `title`, `discountType`, `discountValue`, `maxDiscountPaise`, `minOrderPaise`, `fundingSource` (merchant|tifo|split), `merchantFundingPercent`, `tifoFundingPercent`, `status` (draft|pending_approval|scheduled|active|paused|expired|rejected), `startsAt`, `endsAt`, `budgetPaise`, `spentPaise`, `eligibility`, `approvedBy`, `approvedAt`, timestamps.
- `merchantSettlements/{settlementId}`: `merchantUid`, `periodStart`, `periodEnd`, `grossEligiblePaise`, `commissionPaise`, `merchantOfferDeductionPaise`, `refundAdjustmentPaise`, `netPayablePaise`, `status` (draft|approved|processing|paid|failed|held), `payoutReference`, `approvedBy`, `paidAt`, timestamps.
- `merchantPayoutAccounts/{merchantUid}`: verified payout destination metadata; access restricted to owner and authorized Admin/backend. Never expose full bank details in merchant UI.
- `financialAuditLogs/{logId}`: append-only Admin and backend audit events.

Use integer paise, not floating-point rupees, for all financial calculations.

## Security and processing requirements

- Browser code must never calculate or write authoritative wallet balances, commission debits, offer debits, settlements or payout status.
- Trusted server-side code (Cloud Functions or another authenticated backend) must process delivered-order transitions, create ledger entries, update cached wallet totals and enforce idempotency in a transaction.
- Firestore rules must deny merchant writes to wallet balances, ledger entries, settlement records, payout account verification fields and approval fields.
- Merchants may read only their own wallet, ledger, offers and settlements; they may create offer requests only for their own merchant UID, with status forced to pending approval and funding source/limits validated server-side.
- Admin access must be checked against the existing trusted admin role document, not a client-supplied role field.
- Customer order data and phone numbers must never be copied into merchant finance documents.
- Payouts must be marked paid only after a verified payment-provider/bank confirmation or a documented Admin reconciliation. Retry only after checking the previous payout reference to prevent duplicate transfers.
- Keep a daily reconciliation report and a weekly settlement run. The weekly period is exactly seven days and must use a documented timezone and cutoff.
- Do not activate paid campaigns unless the funding owner, cap, discount cap, eligibility, start/end dates and available budget are recorded.

## Merchant UI requirements

- Wallet overview: available balance, pending weekly settlement, next settlement date, lifetime earnings.
- Itemized ledger: date, order/campaign/reference, transaction type, gross amount, commission, offer deduction, refund/adjustment and net effect.
- Offer center: separate tabs for TIFO Offers and My Offers; show who funds each offer, discount, cap, dates, status and spend.
- Merchant must see the amount remaining after all applicable deductions and the full reason for every deduction.
- Weekly payout history: period, net amount, status, payout reference and failure/hold reason where applicable.

## Admin UI requirements

- All-shop financial overview and shop-level drilldown.
- Review/approve/reject merchant offer requests.
- Configure per-shop TIFO-funded campaigns and budget caps.
- View each offer's funding split, spend and remaining budget.
- Review weekly settlements, hold/approve/reconcile payouts and export reports.
- Search and filter ledger entries; every manual adjustment requires a reason and audit record.

## Rollout order

1. Confirm canonical delivered-order amount fields and current Firestore rules.
2. Implement and test trusted ledger processor and idempotency.
3. Implement security rules and test merchant/admin isolation.
4. Build merchant Wallet and Offer Center against the ledger.
5. Build Admin campaign, finance and weekly settlement controls.
6. Test duplicate delivery events, cancellation, partial/full refund, expired offers, insufficient campaign budget and failed/duplicate payout.
7. Deploy only after staging verification; never test real payouts with live merchant funds.
