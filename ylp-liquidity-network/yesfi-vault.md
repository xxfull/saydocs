# YesFi Vault

### Overview

The YesFi Vault is the vault of the YesFi Official YLP (YesFi Liquidity Provider). Users deposit USDC for vault shares, support the Official YLP's liquidity provision, and share its profits and losses pro rata.

YesFi uses a Request for Quote (RFQ) model: users select trade terms, YLPs return executable quotes, and once the user confirms, the YLP taking the order fulfills it. The YesFi Official YLP is one of these YLPs, and the capital it uses to quote and take orders comes from this vault.

|                       | External Partner YLP | YesFi Official YLP      | Community Vaults      |
| --------------------- | -------------------- | ----------------------- | --------------------- |
| Operated by           | Partner market maker | YesFi                   | Other YLP operators   |
| Source of capital     | Own capital          | YesFi Vault (this page) | That YLP's vault      |
| Open to user deposits | No                   | Yes                     | Planned, not yet open |

* **Live now:** The Perps Vault, providing liquidity for perpetuals. The Options Vault is coming soon and will provide liquidity for Flash Options, 0DTE options, and regular options; rules will be announced separately.
* **Asset:** USDC, deposited from and redeemed to your YesFi account.
* **YesFi's stake:** YesFi deposits and holds shares just like users, sharing profits and losses at the same NAV. YesFi's shares are not a subordinated first-loss tranche and do not guarantee principal or returns.
* **Zero fees:** No management, performance, subscription, redemption, or transfer fees. Trading costs are built into YLP quotes and are separate from the vault.

The Official YLP has no order-taking priority. Over the long term, YesFi will open a multi-YLP network and community vaults, with the Official YLP quoting as one of the YLPs.

### How It Works

Vault capital is used by the YesFi Official YLP to quote and take orders, and to meet the payment and payout obligations of the orders it takes. The Official YLP's market-making P\&L is reflected in the vault's NAV and shared by holders pro rata.

#### Sources of Returns

| Business                               | Main drivers of vault P\&L                                |
| -------------------------------------- | --------------------------------------------------------- |
| Perpetuals                             | Quoted spreads, position P\&L, funding, and hedging costs |
| Options (once the Options Vault opens) | Premiums, actual payouts, and risk-management costs       |

Neither spreads nor premiums equal net profit: trader gains, hedging costs, and market moves can all cause vault losses.

#### Risk Management

The Official YLP manages risk on net portfolio exposure and follows a full-hedging strategy, hedging directional exposure on external venues. Hedging is done at the portfolio level, not by replicating each order; full hedging is a strategy, not a guarantee of zero exposure at every moment.

#### Shares and NAV

* **Shares:** When a deposit takes effect, it is converted into shares at the NAV of that update. The number of shares does not change afterwards; vault P\&L only changes the NAV.
* **NAV:** The USDC value of one share, updated daily at 00:00 UTC.
* **APR:** An annualized rate derived from recent NAV changes, updated daily. For reference only; it does not represent future returns.

**My Equity = shares held × latest NAV**

Example: with a NAV of 1.0001 when the deposit takes effect, depositing 10,001 USDC yields 10,000 shares. If the NAV later rises to 1.0200, those shares are worth 10,200 USDC; if the NAV falls, their value falls too.

For how quotes are requested, compared, and executed, see YLP Liquidity Network.

### Deposits and Redemptions

Deposits take effect at the next 00:00 UTC and start earning from the next day. Redemption amounts are fixed at submission and arrive in your YesFi account on T+2.

| Action   | On submission                                                                      | Afterwards                                                                                                    |
| -------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Deposit  | Debited from your YesFi account and shown as Pending; can be withdrawn at any time | At the next 00:00 UTC, converted into shares at that day's NAV and starts earning; can no longer be withdrawn |
| Withdraw | The pending deposit is returned to your YesFi account in full immediately          | —                                                                                                             |
| Redeem   | Amount fixed at the latest NAV; the shares exit immediately and stop earning       | Credited to your YesFi account at the second 00:00 UTC after submission; the amount does not change           |

* Minimum deposit: 100 USDC.
* Example: a deposit submitted any time on 11/25 takes effect at 11/26 00:00 UTC; a redemption submitted on 11/25 arrives at 11/27 00:00 UTC.
* Redemptions cannot be withdrawn after submission.

#### How to Deposit

1. On the vault page, click Deposit and enter an amount (at least 100 USDC and no more than your YesFi account's available balance).
2. Choose whether to lock: with no lock, you can redeem any time after the deposit takes effect; choose 1 / 2 / 3 / 30 / 60 / 90 / 365 days to earn Y rewards, and tick to confirm the early-redemption rule.
3. Optionally apply a vault APR boost coupon.
4. After submission the deposit shows as Pending; before the next 00:00 UTC you can withdraw it from My Equity or My Positions.

The deposit window shows estimated daily and annual returns at the current APR, plus estimated Y rewards. All are estimates.

#### How to Redeem

1. Click Redeem and enter an amount, or choose 25% / 50% / 75% / Max.
2. Unlocked deposits are redeemed first; any remainder is redeemed early from locked deposits, and the window shows the returns and Y you would forfeit.
3. Confirm to submit. The amount is fixed at submission, shown as Redeeming, and arrives in your YesFi account on T+2.

| Redemption type | Applies to                | Amount received                                             |
| --------------- | ------------------------- | ----------------------------------------------------------- |
| Normal          | No lock, or lock-up ended | Value of the shares at submission (principal + returns)     |
| Early           | During the lock-up        | Principal only; returns and Y on that portion are forfeited |

### Lock-ups and Y Rewards

Deposits are unlocked by default and can be redeemed any time after they take effect. Locked deposits also share the daily Y reward pool; the longer the lock, the larger the share.

| Lock-up      | 1 day | 2 days | 3 days | 30 days | 60 days | 90 days | 365 days |
| ------------ | ----- | ------ | ------ | ------- | ------- | ------- | -------- |
| Y multiplier | TBD   | TBD    | TBD    | 1.3     | 1.6     | 2.0     | 3.0      |

* **How Y is shared:** YesFi sets a daily Y total, shared among locked deposits that take effect that day in proportion to principal × multiplier. Unlocked deposits receive no Y.
* **When Y arrives:** Each deposit's Y is fixed when it takes effect and shown as Expected; it is credited in full when the lock-up ends and counts toward the Rewards Center.
* **Early redemption:** You can redeem early during the lock-up, but only principal is returned; returns and Y on that portion are forfeited.
* **APR boost coupons:** Vault coupons can be applied at deposit for extra APR.

**Y for a deposit = daily Y total × (principal × multiplier) ÷ sum of (principal × multiplier) of all locked deposits taking effect that day**

Example: the daily Y total is 10,000. A deposits 2,000 USDC for 90 days (weight 4,000) and B deposits 625 USDC for 60 days (weight 1,000). A receives 8,000 Y and B 2,000 Y, each credited when unlocked. If A redeems half early during the lock-up, 4,000 Y is cancelled and the remaining 4,000 Y is credited at unlock.

Vault Y is the same Y as in the Rewards Center and counts toward your cumulative Y and tier once credited.

### Page Metrics

Vault page figures update with the NAV daily at 00:00 UTC; your own figures refresh immediately after you deposit, redeem, or withdraw.

| Metric              | Meaning                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| APR                 | Annualized rate derived from recent NAV changes; for reference only                                           |
| TVL                 | Current value of all effective deposits in the vault, including YesFi's shares                                |
| My Equity           | Current value of your effective deposits (principal + returns), excluding pending and redeeming amounts and Y |
| Cumulative PnL      | All returns earned since your first deposit, including redeemed portions, excluding Y                         |
| Yesterday's PnL     | Returns from the most recent NAV update                                                                       |
| Redeemable / Locked | Current value of unlocked / locked deposits; together they equal My Equity                                    |
| Pending             | Submitted deposits not yet effective; can be withdrawn                                                        |
| Redeeming           | Submitted redemptions not yet credited, with the credit date                                                  |
| Y Rewards           | Sum of expected and credited Y, with the amount credited at unlock shown separately                           |

My Positions lists each deposit's equity, principal, status, lock-up, returns, and Y. Activity History lists every deposit, redemption, and withdrawal with its status.

### Transparency

The vault page discloses the contract address, fund allocation, and holder ranking.

* **Vault contract:** The onchain address holding vault funds, viewable on a block explorer. Address: `0x________________ (TBD)`
* **Fund allocation:** Published every 3 months, showing how funds are split between the onchain contract and market-making accounts, with the as-of date.
* **Holders:** Top 100 holders and the current user's share, updated daily; YesFi's official address carries a YesFi tag.
* **Chart:** One data point per day for TVL and cumulative vault returns.

### Risk Disclosure

The vault is not principal-protected. Only deposit funds you can afford to lose.

* **Possible losses:** The vault's NAV rises and falls with the Official YLP's P\&L, and holders may lose principal. YesFi's shares bear P\&L on the same terms and are not first-loss protection.
* **No guaranteed returns:** APR reflects past performance and does not represent future returns.
* **Hedging risk:** Execution delays, basis risk, insufficient liquidity, and counterparty risk on external venues can make hedges ineffective.
* **Smart contract and operational risk:** Contract, system, or operational failures may cause losses.
* **Liquidity:** Redemptions arrive on T+2; early redemption of locked deposits returns principal only.
* **Vault closure:** In extreme cases YesFi may close the vault and return funds in proportion to what is actually payable, with notice by announcement.

### FAQ

**Can vault shares be transferred?** No. Shares are records within your YesFi account, not onchain tokens.

**Do I earn on the day I deposit?** No. Deposits take effect at the next 00:00 UTC; only NAV growth after that counts toward your returns.

**Can the redemption amount change before it arrives?** No. The amount is fixed at submission and credited unchanged.

**Does My Equity include Y rewards?** No. My Equity covers principal and returns of effective deposits only; Y is shown separately.

**Why do the chart and the TVL at the top of the page differ?** The chart updates once daily at 00:00 UTC, while same-day redemptions are deducted from the top TVL immediately.

**Can the vault lose money?** Yes. The vault bears the Official YLP's P\&L pro rata; its NAV can fall and you may lose principal.

**Can I redeem only part of my position?** Yes. Enter any amount up to your redeemable limit; remaining shares keep participating in vault P\&L.

**Locked value includes returns, so why does early redemption return only principal?** Locking earns Y rewards; exiting early forfeits that deposit's returns and Y and returns principal only. Unlocked deposits have no such restriction.

**Does a lock-up renew automatically?** No. Once unlocked, the deposit becomes redeemable and keeps earning; to earn Y again, redeem and deposit again with a lock-up.

**When will the Options Vault open?** Soon. Timing and rules will be announced separately.
