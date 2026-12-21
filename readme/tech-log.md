---
description: >-
  Release notes for YesFi, including new features, improvements, and bug fixes
  by version.
icon: layer-plus
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/KiKbOTrmqLWnXHD7ZyeJ/guan-wu-sayfi/chan-pin-geng-xin
---

# Tech Log

{% updates format="full" %}
{% update date="2026-12-21" %}
## 1.1.6.2

* The Vault now opens on your equity and positions. Deposits that are pending confirmation or not yet accruing interest are included in equity. The Vault agreement must be accepted before the first deposit.
* Vault deposits can be made without a lock, or with a selected lock period.
* Vault redemption: Unlocked positions can be redeemed at any time, with funds returned to the account immediately. Arrival timing is shown in calendar days.
* Withdrawals: The amount can be entered only after the asset, network, and destination address are selected. A platform address is processed as an internal transfer.
* Deposits: A deposit address is issued only for the selected network.
* Perpetual trading: When an underlying undergoes a stock split or reverse split, the related contracts are paused, order entry is unavailable, and the pause and expected resume times are displayed.
* Perpetual positions: The position view includes the information required to adjust margin. During a trading pause, the reason is shown, and closing or adjusting margin is temporarily unavailable.
* Candle Streak and Peak Performance each provide a separate simulation mode, so rules can be reviewed with simulated funds before switching to live trading.
* 0DTE options: Strikes are listed from high to low, with calls above puts. The page opens on contracts within about 1% of the current price.
* Options lists: 0DTE, Regular, and Flash Options share the same list actions and bottom spacing, so content remains clear of the bottom bar on mobile. Options history supports pagination.
* Markets: The 24-hour high, low, and volume are calculated from 5-minute candles and remain unchanged when the chart interval is switched.
* iPhone Duo: The inner and outer screens use their respective side navigation. Standard phones retain the original main navigation layout.
{% endupdate %}

{% update date="2026-12-14" %}
## 1.1.6.1

* Before you deposit to the Vault, estimated earnings are shown using the daily settlement rule, so you can compare them with the lock period.
* Vault positions show whether a position is locked, when it next unlocks, and boost interest already paid. Unlocked positions are marked as redeemable at any time. Amounts and earnings are shown to two decimal places, with the remainder rounded down to match what you actually receive.
* A Vault boost coupon expires if you redeem early during the lock period, and this is stated before you confirm. If the annualized rate is negative, earnings are shown as they are. A very small balance can still be redeemed in full.
* Y Rewards can be viewed for the current sub-account, and rewards earned by that sub-account are counted separately.
* On the deposit page, entering an amount shows the fee, conversion rate, estimated amount received, and estimated arrival time. TRON deposits are quoted from the amount you enter. The fees shown match what is actually charged.
* On the Assets page, a deposit still on the way is marked as arriving, so you can see it is being processed before it is fully credited.
* Deposit and withdrawal details show how far each transaction has progressed. Withdrawal status updates automatically, and the notification confirms when it has arrived, without refreshing the list.
* Fund history stays in place when the list refreshes in the background.
* Perpetual orders can be placed by contract quantity or by the cost amount you want to use, for both market and limit orders. For a limit order placed by amount, the filled quantity is set from the execution price within your budget. Take-profit and stop-loss cover the full fill.
* In Peak Performance, a multi-selection can be cleared in one tap. Candle Streak accepts up to 30 orders at a time.
* Sign-in and security: You are reminded to add a recovery email if you do not have one, so you can reset your password later. Profiles no longer ask for a nickname or birthday. When binding Google Authenticator, you can copy the key instead of typing it character by character.
* On a short phone screen, when the keyboard opens, the input in deposit, withdrawal, and Vault dialogs stays visible and is not covered or closed by the keyboard.
{% endupdate %}

{% update date="2026-12-08" %}
## 1.1.6

* Peak Performance: You can select several outcomes and place them together, instead of confirming each one separately. The English order button now says Confirm.
* Prediction order list: When there are many choices on the right, you can drag and flick through them instead of using only the arrows. The Candle Streak price follows the latest candle close.
* Deposits and on-chain withdrawals: Choose the asset first, then the network. Assets and networks show icons, and a default network is not shown as selected until you confirm it. Your last asset and network are remembered for the next time.
* Deposits: USDT is available on TRON. After you choose TRON and USDT, you can get a deposit address for that network and see the arrival details.
* Vault: A new contract vault lets you deposit assets, choose whether to lock them, and redeem when the term ends or the rules allow. The same page shows your positions, holder rankings, where funds are allocated, the earnings chart, and each activity record.
* Vault boost coupons: If you have an available coupon, you can apply one when depositing. The extra earnings from that coupon are shown so you can compare them with a deposit without a coupon.
* Vault redemption: Before you submit, a preview shows the estimated amount you will receive and any reward given up for an early redemption. You can change the amount or cancel before confirming.
* Block explorer: Vault deposits, redemptions, and boost payouts can be looked up by address. On the Vault page you can copy the contract address or open the matching record.
* Sign-in: New accounts need a password. If this device already has a passkey, you can sign in with fingerprint or face recognition directly, without opening More options. If you cancel or verification fails, the reason is shown.
* Mobile browsers: X sign-in stays in the current page and returns to the sign-in flow when authorization finishes, without switching between browsers.
* Regular Options positions: The position list opens and pages faster, including when you change the expiry or return to the page.
* Add to Home Screen: Each launch from the home screen checks for a new version. Opening MetaMask on iOS is smoother and no longer stays on a spinner. The page height stays stable, so content at the bottom is not cut off.
{% endupdate %}

{% update date="2026-11-26" %}
## 1.1.5.2

* Added **Peak Performance** to Prediction Markets. You can view current-round payouts and your own orders. Positions highlight outcomes that are still possible.
* Peak Performance and Candle Streak odds now use historical occurrence frequencies, with payouts up to 600x. In Candle Streak, a candle is flat when its opening and closing prices match to two decimal places
* Prediction history now shows settlement amounts and estimated PnL, with statistics covering the full cycle. After switching accounts, only the current account's positions and results are shown
* Deposits now support **USDT**, with quotes for conversion into the platform's settlement asset. Withdrawal notifications now link to on-chain transactions
* Regular Options now support amount-based purchases. Limit orders show the budget before execution and the filled quantity and execution price afterward. When quotes are high, purchase quantities are capped at the maximum affordable amount, with a clear balance sufficiency indicator
* Regular Options now support shareable PnL images in light and dark modes. Positions can be filtered by expiry date and show execution and exit times. Positions and orders stay up to date after account or asset switches and network recovery
* 0DTE Options buyback prices now stay within the tradable range. Opening, early closing, and expiry settlement are temporarily fee-free
* Unrealized PnL in the asset overview now uses current positions. The desktop contract list shows the latest 10 trades and position quantities. Prediction positions are now included when checking whether a sub-account can be deleted
* Candle Streak charts now remain stable during sideways markets, with smoother price updates. Settled Flash Options history now shows on-chain transaction records. Payout notifications are clearer in light mode
* Order placement, position closing, and settlement are now faster across Perps, Regular Options, Flash Options, and Prediction Markets. Market prices update sooner, and quote updates no longer wait for position sizes and funding rates
* Reduced unnecessary requests when navigating Regular Options and Prediction Markets. Automatic refresh now pauses when a page is in the background
* Improved foldable device layouts. Candle Streak now shows the chart on the left and the order panel on the right on the inner screen, with navigation in the sidebar. After adding the app to the home screen, installation prompts no longer cover sidebar navigation
* The Signals page now shows current positions. The Benefits page now supports returning to the previous level. Funding rate displays are clearer. The block explorer now shows opening and settlement transactions for Peak Performance.
{% endupdate %}

{% update date="2026-11-16" %}
## 1.1.5.1

* Desktop Assets lists for records, funding fees, perpetual positions, options positions, orders, insurance, Flash Options, and Prediction Markets now paginate and show total counts.
* Options and 0DTE options now use the new fee schedule. Expiry charges delivery fees only.
* During the last 30 minutes before settlement, Options and 0DTE option quotes use the period's average price. Stale prices trigger an active refresh, and delayed quotes immediately reconnect.
* In the settlement window, Options and 0DTE option positions use the live average price for estimated value. Position quantities include filled opening orders only, not pending limit orders.
* Options closes now submit the entered quantity and cannot exceed the position. Estimated P\&L truncates after four decimal places.
* Account notifications now include position changes. Fully losing option settlements and Prediction Market order statuses also send notifications. Message bodies no longer show product or position IDs.
* On mobile, Options positions open on a dedicated page. 0DTE option positions can sort by expiry.
* Candle Streak now separate current positions from next-round predictions. The countdown runs in 60-second rounds.
* Candle Streak results now show **Hit** or **Miss**. The rule description is updated accordingly.
* Candle Streak only correct unaligned bars for delayed data. Reconnection requires consecutive mismatches. Closed bars no longer change from stale data.
* After adding the app to the home screen, the header remains opaque and the BETA badge stays visible.
* Samsung Internet now supports installation. You can add the app again after removing its shortcut. Installed apps no longer receive repeated prompts.
* Android sign-in with X now returns to Chrome.
* Wallet signature pages remain open after an incorrect password and close automatically after a successful signature.
{% endupdate %}

{% update date="2026-11-08" %}
## 1.1.5

* Added **Options**, **0DTE Options**, and **Candle Streak** for Prediction Markets.
* Candle streak odds now use the most common trend in each 60-second window. Order amounts must stay within the product's allowed range.
* Candle streak orders show the opening hash while active and the settlement hash after settlement.
* Options now use a numeric keyboard for mobile amount entry. On desktop, opening a position uses a modal with only the sell-to-close action.
* The Options header now keeps the near-expiry notice visible and shows the cutoff time.
* The quote table defaults to the nearest tradable expiry. You can limit strikes to prices near the current price.
* The order-panel P\&L chart centers its horizontal axis on the strike price. Premiums below $0.01 retain four decimal places.
* Unrealized P\&L uses the higher of the purchase price or intrinsic value before expiry. After expiry, it uses intrinsic value and refreshes the position.
* Assets now have a dedicated options ledger. 0DTE option history can filter by whether the position entered its expiry day at opening. Closed records remain visible.
* Position history now paginates without interrupting the page you are viewing when new settlements arrive.
* Options position details now show filled quantity, average exit price, and delivery fees. Settlement and delivery fees appear separately.
* Options limit buys now freeze funds when placed. Partially filled or expired amounts release according to the final execution result.
* Options quotes now keep fixed bid and ask depth. When no bid exists, the buyback price shows the recovery value. Ask prices use only a cap and no longer shift whole price levels.
* Invitation posters can now be saved to your photo library. In Telegram Mini Apps, long-press to save.
* Explorer now displays on-chain activity for Options, 0DTE options, and Prediction Markets.
* Perpetual limit orders now explain the trigger price.
* Sign-in now prompts you to use an existing device passkey. Used authenticator backup codes are marked.
{% endupdate %}

{% update date="2026-10-30" %}
## 1.1.4.2

* Quotes and candlestick updates are more stable, with fewer price flickers on the chart.
* Expiry settlement uses the platform index TWAP consistently; payout and fee amounts match what you see on the position screen.
* After you lock a streak selection, you can place repeat orders in the same zone. Order history shows in-progress counts and localized copy. Fund activity lists no longer appear empty on tablet-width layouts.
* **Passkeys**: If this device already has a passkey, we prompt or offer to sign in with it. Bitget is in the wallet list. Google Authenticator backup-code reset copy is clearer.
* On perpetual charts, open positions and working orders appear as compact banners; tap to see margin and P\&L.
* Vouchers no longer apply to Flash, range, volatility products, or contracts. Option premium inputs stay locked when your balance is below the minimum order size.
* The Open orders tab badge counts the full order list, so the number stays accurate.
{% endupdate %}

{% update date="2026-10-23" %}
## 1.1.4.1

* Added passkey support. Users can bind or remove a passkey, then sign in with fingerprint or face authentication.
* Perpetual candlestick charts can now show or hide position lines. The one-click close button is consolidated and indicates existing take-profit or stop-loss settings.
* MetaMask now opens more reliably from PWAs through its native protocol. Signed-in users restore their signing wallet when it uses the same address, reducing signature failures after network switches or refreshes.
* Signed-in users can open deposit and withdrawal flows without a sign-in overlay. Updated the Flash Options onboarding video link.
* Telegram Desktop now requests a wider fullscreen viewport for a more spacious layout.
* Advanced task thresholds and winning streaks no longer require completing the new-user module first. Progress starts with the next valid trade. Daily tasks still require the new-user module.
* Explorer on-chain wallet transaction lists now load faster.
{% endupdate %}

{% update date="2026-10-19" %}
## 1.1.4

* Improved layouts for foldable and wide-screen phones. Homepage charts, promotions, and Benefits are clearer. Markets now show the list beside details. Perpetuals and Signals use a chart-left, order-right layout. Insurance fills horizontal screens, and filter tags no longer truncate.
* Opening orders and margin adjustments now show the estimated liquidation price. Stop-loss prices cannot cross the current price. Take-profit and stop-loss settings compare against the live price to avoid immediate triggering.
* Desktop transfer history now includes a fee column. Outgoing transfers show the gross amount. Incoming transfers show the net received amount.
* Web and PWA users can now open mobile wallets with WalletConnect. Improved deposit and withdrawal dialogs, session handling, address requests, and pairing-failure messages.
* Long-pressing a candlestick now shows only OHLCV data. Dragging follows the active candle. Perpetual charts now display unrealized PnL on position lines. Desktop chart heights are adjustable.
* Added an instructional video to the Flash Options onboarding flow. Small funding rates now use threshold displays. Combo supports resubscription and basket odds. Volatility vouchers prioritize full descriptions when space allows. Pair positions show real-time net differences.
* Invitation links can now issue vouchers. The app automatically detects the invitation code before redemption.
* Email verification now synchronizes across devices. Resend-email messages follow the selected language.
* Insurance orders now explain and block leverage outside the eligible coverage range. Funding fees deducted from margin no longer incorrectly link to on-chain transactions in history.
* Improved deposit-amount validation. Daily PnL now includes liquidated closing positions.
{% endupdate %}

{% update date="2026-10-14" %}
## 1.1.3.1

* Added **Google Authenticator** binding and reset. Repeated verification failures now lock the flow and show the remaining time.
* Total assets on the homepage and Assets page now include unrealized PnL. Perpetual balances update with PnL, while margin utilization excludes unrealized profit from its denominator.
* Position cards now show the entry price by default and the mark price when expanded. Take-profit and stop-loss panels show live, color-coded mark-price changes.
* The Current Orders tab now shows the number of open orders. Market-page headline prices now align with candlestick closing prices.
* Insurance charge notifications now omit long transaction hashes. Insurance payout notifications use clearer copy.
* Mobile operation cards are fully tappable. Narrow layouts stack total assets and deposit or withdrawal actions on the right. Options trading panels now adapt to short and wide screens, including period-tier layouts.
* Improved layouts for foldable phones, including iPhone Duo.
* Insufficient balance, request timeout, rate-limit, and maximum-order-limit errors now provide clearer guidance.
* Extreme volatility no longer automatically suspends Flash Options products. Orders are also easier to place during normal market conditions.
* Prediction Markets no longer use a separate account-level 24-hour window. Product-wide risk controls and platform circuit breakers remain in place.
* Upgraded the trading circuit-breaker and capacity system. Updated withdrawal review rules and made concurrent deposit-address requests more reliable for new wallets.
* Oracle now provides 10-second candlesticks for more detailed short-term price movements.
* Operations can now issue insurance vouchers.
{% endupdate %}

{% update date="2026-09-24" %}
## 1.1.3

* Perpetual take-profit and stop-loss settings now suggest a reasonable price range and estimate closing PnL before order confirmation.
* Flash Options vouchers now deduct balances consistently with the voucher amount. Settlement reward messages are more accurate.
* Options pages now receive only currently visible data. This improves responsiveness and reduces battery and bandwidth use.
* The site and market lists now load faster.
* Built-in wallets, including Binance, and browser-extension wallet sign-in are more reliable. Telegram Mini App sharing and fullscreen mode are improved.
* Asset-migration failures and cancelled signature prompts now use shorter, friendlier messages.
* Membership-card promotion gifts and promotional bundles now align correctly without disrupting the layout.
* Funding-rate displays and insurance calculations now prioritize the latest configuration. The current funding rate remains visible without open positions.
* Flash Options odds now change sooner when markets become quiet. Pair Options odds are more appropriate during extreme market conditions.
* Reducing margin now tightens the maximum available leverage. Reward distribution, voucher usage, and first-trade invitation tracking are more reliable.
{% endupdate %}

{% update date="2026-09-14" %}
## 1.1.2.1

* Homepage carousels now support separate mobile images. Mobile banners and navigation fit more comfortably. **Add to Home Screen** guidance is shorter.
* Removed **One-click Claim** from Benefits. Invitations now show failed review results. Reward Box and voucher issuance tracking is more reliable.
* Mark prices on collapsed position cards now display in full.
* Combo, Pair, and Trend Flash Options candlesticks now backfill and catch up after reconnection. Chart switching causes less jitter.
* Asset logos now load more smoothly.
* Higher account-risk levels now apply stricter single-order limits for Perpetuals and Flash Options. High-leverage opening ratings are more accurate.
* Perpetual trading no longer uses a 24-hour cumulative order window or tiered per-order hard caps. Platform-wide risk controls still apply during execution.
* Rejection messages now use consistent wording and state why an order cannot be placed.
* User profiles for withdrawal and trading reviews now update sooner after rule changes. Withdrawal validation responds faster.
{% endupdate %}

{% update date="2026-09-10" %}
## 1.1.2

* Rebuilt the rewards task system with new-user rewards, daily challenges, and weekly benefits vouchers. Invitation risk controls are stricter. Reward Boxes now refresh sooner after crediting.
* Telegram, Google, and Apple now appear in one row on the sign-in page. Sign-in now automatically links the EOA and trading account.
* The footer contact email now opens the mail client directly.
* Perpetual order confirmation now shows take-profit, stop-loss, and limit prices. Fixed opening orders with attached TP/SL. TradingView now clears stale contract markers and uses an updated local-layout version.
* Flash Options candlesticks now catch up after navigation or network delays. Charts no longer show gaps or stretched wicks. Combo, Pair, and Trend canvases also stay synchronized.
* Updated Flash Options voucher eligibility. Settled winning positions and exercise income now hide voucher-offset copy. The weekly benefits-voucher claim flow is clearer.
* Market tickers retain the latest price while paused on hover. Copied share links and desktop-wallet addresses now show a toast.
* Position-card mark prices no longer truncate. Homepage and desktop-wallet **Day P\&L** and **Available** now omit redundant `USDC` suffixes.
* Split the Perpetuals onboarding insurance explanation into two steps. On mobile, **How to trade?** now appears beside Insurance. Shared position cards no longer crop logos or statistic columns.
* **Beats**, **Trend**, and **Steps** odds now decrease immediately with volatility and recover at a controlled rate. Improved Mix heat, quiet-market caps, and frozen near-band pricing to reduce price flashes and full-grid `1x` odds.
{% endupdate %}

{% update date="2026-09-02" %}
## 1.1.1.1

* Failed sign-ins and wallet signatures now show lightweight toast messages. Signature-confirmation dialogs now stay above page elements.
* **MAX** now uses the full available balance for withdrawals and internal transfers. Particle migrations now transfer only available balances. Tiny amounts no longer trigger migrations.
* Failed internal transfers now show the specific reason. Transfer copy no longer promises instant delivery. Processing states now use clearer pill labels.
* Mobile **Moves** and **Trend** Flash Options now highlight maximum loss in red. **Combo** and **Pair** Flash Options prices and charts now stay in sync more promptly.
* One-second Flash Options candlesticks now continue correctly after navigation. Candle closes are more accurate. Winning settlements no longer show misleading voucher-offset copy.
* Paper trading no longer applies real checkout vouchers. Market funding rates now prioritize real-time push values.
* Renamed **Blind Box** to **Reward Box**. Membership cards and Y Points guidance are clearer. New-user guidance now focuses on learning rather than gamification.
* Insurance position cards are more compact. Amounts now use a consistent `$` prefix. Empty hashes and negative values are easier to read.
* **Add to Home Screen** now supports more Android browsers, iOS Safari, and iOS Chrome. The OKX in-app browser no longer shows an installation prompt. iOS onboarding for Flash Options and Perpetuals now avoids crashes and scrolling issues.
* Improved **Beats** odds pricing. Near-term grid volatility better reflects 60-second markets. Extreme conditions now reduce anomalous and inverted odds.
{% endupdate %}

{% update date="2026-08-28" %}
## 1.1.1

* Added **Telegram** social login. It can now be used as the primary sign-in method.
* Standardized option directions as **Buy Call** and **Buy Put**. Signal prices now animate more clearly and show 24-hour changes.
* Improved tab readability on Assets and Flash Options. The selected tab now centers automatically. Perpetual trading now shows the funding rate compactly below the latest price.
* Added a dedicated reward category in the notification center. Refined reward templates so they do not mix with operational announcements.
* Improved Explorer deposit recognition and address parsing. Deposit and withdrawal details now include the chain and on-chain transaction hash.
* Pair and Combo Flash Options now notify only listed combinations. Delisted combinations no longer send stale odds. Notifications now subscribe precisely by catalog, reducing unnecessary broadcasts.
* Added first-time trading guidance for Flash Options and Perpetuals. Signed-in users see a welcome guide on their first visit. Select **How to trade?** to replay it.
* Paper-trading completion now prompts visitors to connect a wallet. Orders and positions now show premiums and payouts after voucher offsets.
* Settled positions now use **Payout** consistently. Transfer records now show their processing status directly. Pending states no longer use misleading color blocks.
* Balances now refresh promptly for both parties after withdrawals and internal transfers. Deployment settings can now configure the footer contact email.
* High-risk strategy triggers can now reduce positions automatically. Manual per-position intervention is no longer required.
* Insurance quotes now estimate implied volatility with the on-chain oracle. Pricing remains more stable during extreme markets.
{% endupdate %}

{% update date="2026-08-25" %}
## 1.1.0.2

* Removed the Splash animation. The app now opens directly to the main interface.
* Desktop **Moves** positions now restore instantly. **Moves** volatility cards now show their tier ranges.
* Returning from market details now restores the previously selected tab.
* The mobile Market tab now shows a red dot when recent signals exist.
* Desktop option candlestick previews no longer cover charts. Navigation now includes a BETA badge.
* Removed the duplicate divider from paper-trading blank tickets. Aligned target-range typography.
* Adjusted selectable image placement on membership-level cards. Improved the V0 display for users below V1.
* Revised and proofread membership benefits and task copy.
* Fixed option short titles, narrow-screen Combo list truncation, and the English **Add to Home Screen** title. Updated the SEO manifest.
* Replaced the footer Discord link with GitBook. Fixed several mobile notification-inbox display issues.
{% endupdate %}

{% update date="2026-08-21" %}
## 1.1.0.1

* Homepage campaign banners now vary for signed-in and signed-out visitors.
* WebSocket compact frames speed up market, odds, and leaderboard pushes. They use less bandwidth and improve stability on weak connections.
* Beats odds now refresh immediately with market changes. Quiet markets and nearby slots now receive more appropriate prices.
* Steps Quick Options now support tiered two-, three-, and five-minute periods. Quotes respond more flexibly during high volatility.
* Beats-option settlements now complete faster. Peak trading periods are less likely to cause settlement backlogs.
* Zero Loss and Double Profit Insurance now process quotes, openings, and closes in parallel. Order waits are shorter.
* Fixed an issue in the market service BBO index calculation.
* Explorer address-operation charts now group low-share types under **Other**. Quick Options copy now uses **Quick Option Open / Exercise** consistently.
* Reward popups now arrive sooner after earning points, vouchers, or coupons. Settlements automatically claim eligible rewards.
* The task center now groups tasks by check-in, trading, invitation, and other types. Each reward uses its matching display style.
* Holiday and birthday benefits now appear separately from daily tasks.
* Reward popups now expire after a reasonable period. Stale reminders, including **Daily Trading Complete**, no longer reappear.
* Missed notifications are automatically resent. Expired records are cleared.
* Improved notification-center line wrapping and benefit displays. Notification-detail external links now use HTTPS.
* Signed-out users no longer see new-user reward guidance on Assets. The page defaults to insurance information and prompts sign-in on other tabs.
* Second-level candlesticks no longer connect opening prices across gaps.
* Fixed PNG exports bug for position and insurance share images.
* Active insurance policies no longer show a redundant **Purchased** label. Improved text contrast.
* Benefit box records now load with pagination. Homepage operations-bar copy can now be selected and copied.
{% endupdate %}

{% update date="2026-08-18" %}
## 1.1.0

* Migrated social login and signing from Particle to Eocene. Embedded wallets continue to use Particle ConnectKit.
* Added a Particle-to-Eocene asset migration flow. Fixed wallet-address rendering and tamper protection on the migration page. Updated the footer.
* Updated Steps-option settlement to use the European-style expiry price. Tiers now use the expiry close against the entry price. Opening odds remain fixed. Intraperiod highs no longer lock a higher tier.
* Prevented Beats-option price updates from rerendering the full React page. This reduces stutter during high-frequency quotes.
* Tightened option quote slots for desktop. Price changes now use red and green backgrounds. Asset-selector hover no longer covers prices. Transparent logos now have white backgrounds.
* Exported share images in the active theme. Preview and export now match. Copy-button icons no longer shift with label changes.
* Changed desktop dialogs from bottom sheets to centered modals.
* Defaulted two-minute option charts to a five-second candlestick interval.
* Removed exercise income from the Moves-option position table. Position tables now scroll horizontally. Fixed empty transaction-hash displays.
* Android **Add to Home Screen** now shows a guide image before the system prompt. Added a Service Worker to meet installation requirements.
* Updated the iOS home-screen banner to use **Add**. Raised the insurance-calculator asset selector to prevent overlap.
{% endupdate %}

{% update date="2026-08-14" %}
## 1.0.9.1

* Added **On-chain Withdrawal** and **Internal Transfer** tabs to the withdrawal modal. Users can now transfer USDC to another platform user's address instantly, with no on-chain fee.
* Added real-time recipient validation for platform account addresses. Clear messages now cover unregistered accounts, system errors, and self-transfers.
* Rebuilt the internal account-transfer modal. Separate desktop and mobile components improve account selection and amount entry.
* Standardized internal-transfer copy as **Transfer**. Added clearer guidance for recipient addresses, main accounts, and the USDC contract.
* Improved counterparty address displays in transaction lists and details. Deposits, withdrawals, transfers, and insurance are now identified more accurately.
* Added a explorer back button, inline in-app links, and safe-area support. Fixed mobile header overlap and navigation issues.
* Transaction-detail **Interaction With** now supports protocol addresses and readable names. Refined the operation-distribution donut chart.
* Added operational announcements to the notification center. Announcements support their own category, detail pages, and controlled deep links.
* Excluded insurance from daily PnL calculations. Removed historical insurance summary rows.
* Improved paper trading with Moves volatility-tier previews and candlestick watermarks. Fixed Beats boundary logic, second-level candlestick sampling, grid proportions, and header entry jitter.
* Fixed Moves volatility-tier percentages and bar heights.
{% endupdate %}

{% update date="2026-08-10" %}
## 1.0.9

* Integrated the YesFi Block Explorer into the main site. Search transaction hashes, wallet addresses, and block heights without leaving YesFi.
* Added latest transactions, automatic refresh, business-type filters, and cursor pagination to the Explorer home page.
* Added transaction details with natural-language descriptions for opening and closing positions, transfers, deposits, withdrawals, funding fees, insurance, and option settlements.
* Added methods, parameters, display events, and asset flows to transaction details. Also added price labels, fees, PnL, penalties, premiums, payouts, and other key fields.
* Added address details with account balances, transaction counts, first and latest activity, and a 30-day operation-type distribution.
* Added block details with synthetic block and parent hashes, a fixed status, configured validator names, distinct traders, recorded amounts, and operation distribution. These fields do not represent L1 consensus data.
* Added Explorer API endpoints for block overviews, Action Mix, address overviews, address operation statistics, and transaction display projections. Business groupings are now unified.
* Added validation for Explorer search input, block-height, cursor, and business-filter parameters. Added display-address and validator configuration. Invalid configuration now fails at startup.
* Added a restricted Explorer reverse proxy and route SEO configuration to the main site. Transaction-hash links now open in-app by default.
* Fixed Explorer amount formatting, transaction narratives, and component structure. Improved Facebook sharing previews.
{% endupdate %}

{% update date="2026-08-07" %}
## 1.0.8.3

* Corrected **Today's PnL** on the Assets page. It now includes realized PnL across all businesses and unrealized PnL from open Perps.
* Unified the cumulative PnL curve with account-overview data. It now refreshes immediately after `account` WebSocket updates.
* Refined daily-PnL refresh triggers. Filters now ignore unrelated accounts, duplicate events, and legacy frames.
* Option candle intervals now adapt to the exercise window. Range keeps the selected interval and dims other tiers.
* Fixed reconnect wicks, unrecoverable page charts, and liquidation-line colors that caused blank TradingView charts.
* Fixed **Add to Home Screen** appearing in installed PWAs. Expanded iOS Chrome installation guidance to three steps.
* Updated invitation rewards to reflect long-term rules. Added same-device and same-IP risk notices, plus invitation review statuses.
* Distinguished bonus-voucher types in blind-box results. Fixed weekly voucher counts, equity fallbacks, and unboxing modal interactions.
* Improved frozen-state displays, first-deposit copy, Burst modal triggers, and option product names.
{% endupdate %}

{% update date="2026-08-03" %}
## 1.0.8.2

* Added staged listing support for 54 stocks, ETFs, FX pairs, indices, and crypto assets. This includes AMAT, ARM, ASML, QQQ, SPY, GLD, GBP, JP225, MINIMAX, and ZHIPU. Availability follows release batches.
* Improved TradingView usability with local layout persistence, interval mapping, and position, order, TP, SL, and liquidation lines.
* Improved the TradingView data-feed and candle-session management. Charts now behave consistently across market, mobile trading, and options pages.
* Added product-introduction dialogs, adaptive Y-axes, and tier names to desktop options. Compacted the right trading panel and fixed Range-option position bubbles.
* Defaulted options to lower or nearby tiers.
* Market charts now default to the daily interval.
* Fixed option-price and payout precision, Pair payout mapping
* Fixed SEO first-screen flickering. Updated asset-information and paper-trading copy.
* Added an entry point for the tech log.
{% endupdate %}

{% update date="2026-08-01" %}
## 1.0.8.1

* Added local options paper trading for Trend, Moves, Range, Steps, Pair, and Combo. It includes virtual balances, orders, positions, and settlement.
* Added top-level market categories for crypto, stocks, indices, commodities, and FX.
* Fixed the Combo paper-trading switcher and Legal links.
* Asset search now matches English, Simplified Chinese, Traditional Chinese, and Japanese names.
* The Current Positions tab now shows open quantities.
* Added SEO-ready multilingual routes, page metadata, `robots`, and a sitemap. Crawlers and visitors without JavaScript now receive readable first-screen content.
* Added **Add to Home Screen** guidance for iOS, Android, Telegram, WeChat, and browser-native installation.
* Added a `penalty` liquidation charge to daily PnL and position-close events. Daily PnL now includes fees and liquidation costs.
* Added `total_pnl` to position-close and asset-delisting ledger broadcasts. Downstream consumers now receive the complete PnL for each action.
* Included opening fees in daily PnL when positions fully close. Unified daily-PnL cursor naming and retrieval.
* Improved WebSocket funding-fee event processing. This prevents funding-fee spikes from delaying user-ledger pushes.
* Improved Charting Library preloading, caching, and same-origin loading. This reduces first-chart load times.
{% endupdate %}

{% update date="2026-07-27" %}
## 1.0.8

* Added a daily cumulative PnL curve with zero-filled dates, business-type aggregation, and tab-specific tooltips.
* Updated the daily-PnL API to query by the `address` parameter. Added aggregation by business type.
* Added real-time daily-PnL processing, fallback ETL, and 30-day backfills for perpetuals, seven option types, and insurance.
* Added a controlled asset-delisting workflow. It stops trading, closes orders and positions, cancels insurance, completes delisting, and clears Redis state.
* Added forced settlement when option prices remain unavailable beyond the timeout. Loss settlements now trigger alerts.
* Added maximum-notional validation by leverage tier.
* Began integrating TradingView Charting Library.
* Fixed candle gaps, OHLC data overwrites, and hidden time axes in fullscreen mode.
* Improved closed-position history queries by prefetching opening fills. Removed per-row correlated subqueries, improved database throughput, and removed redundant indexes.
* Migrated Admin logging to go-kit. Logging and runtime configuration now use a unified structure.
{% endupdate %}

{% update date="2026-07-21" %}
## 1.0.7.1

* Split position margin into user margin, bonus-voucher margin, and total margin. Added voucher usage, recovery, and opening snapshots.
* Simplified deposit details in Explorer. `DEPOSIT` entries no longer show an irrelevant **To** row.
* Renamed the Explorer **From** column to **Address**. This avoids ambiguity for deposits, withdrawals, and transfers.
* Explorer no longer shows empty rows or empty JSON when Extra Data has no valid fields.
* Unified copy across YesFi products, the task center, insurance, and empty states. Corrected strategy descriptions.
* Updated the invitation page to use a unified invitation-code field. Adjusted task thresholds and progress copy.
{% endupdate %}

{% update date="2026-07-14" %}
## 1.0.7

* Added bonus vouchers. They can offset opening fees, margin, insurance premiums, losses, closing fees, and funding fees.
* Updated partial-close release order. Losses release voucher offsets first, while profits release user margin first.
* Prioritized vouchers for partial-close fees, liquidation penalties, and funding fees.
* Updated insurance quotes to use user margin. Risk, liquidation price, and position safety calculations continue to use total margin.
* Added an optional `category` field to `/exchange/symbols` for market classification and filtering.
* Added the `account` WebSocket topic. It unifies balance, position, and ledger updates, replacing the legacy ledger topic over time.
* Added ws-hub multiplex delivery, batched Oracle updates, multi-pair ticker aggregation, and symbol-based candle refreshes.
* Added in-process Beats pricing, multi-tier warnings near liquidation, and a funding-fee user feed. This reduces independent services and duplicate pushes.
* Replaced manually selected Combo assets with predefined combinations. Range now supports multiple profitable intervals. Refined tiers and payout models for Moves, Steps, and Pair.
* Upgraded charts with technical indicators, drawing tools, fullscreen mode, logarithmic scales, countdowns, second-level intervals, and mobile indicators.
* Rebuilt the signals page, desktop trading area, and options explanation flow. Improved Moves zone rulers, animations, and tier interactions.
* Added YFV Payment, YFV Receive, and formatted Extra Data in Explorer. Option details now use consistent percentages, payouts, and multi-value displays.
* Added Kraken as a market-data source, price ordering, and asset-delisting monitoring.
{% endupdate %}

{% update date="2026-06-16" %}
## 1.0.6

* Added opening, underlying, settlement, and payout delivery for Trend, Range, Combo, Pair, Moves, and Steps.
* Added the Beats short-duration product, its positions and liquidity pool, and WebSocket delivery.
* Added target-move and range configurations for Trend, Range, and Moves.
* Added mistaken-deposit recovery requests and handling, with token-recovery data structures.
* Migrated market, insurance, and Explorer list endpoints to cursor pagination.
* Unified opening prices and WebSocket spot prices to reduce Oracle source differences.
* Improved read performance for positions, orders, and transfer records.
* Retired legacy Class A FlashOption tables and settlement paths. Options now use product-level APIs.
{% endupdate %}

{% update date="2026-05-28" %}
## 1.0.5

* Added listing, order placement, position history, and settlement for Flash options.
* Added the first trading components for Trend, Beats, Combo, Pair, Steps, and Range.
* Added the unified `protections/set` endpoint for take-profit and stop-loss settings.
* Added a unified chain-configuration endpoint in Chain Sync. Core now retrieves withdrawal fees and minimum amounts dynamically at startup.
* Added account addresses to deposit-ledger broadcasts and closing transaction hashes to position responses.
* Fixed historical position mappings, TP/SL direction and full-position quantities, and frozen-balance releases after limit-order cancellation.
* Fixed empty-account insurance queries, policy filtering, and margin-adjustment message compatibility.
* Improved insurance purchasing, replacement, and quote hot paths to reduce repeated I/O.
* Hardened EIP-712 timestamp replay protection with Redis in Gateway.
* Renamed the `JPY` trading asset to `USDJPY`.
{% endupdate %}

{% update date="2026-05-25" %}
## 1.0.4

* Added Flash options, contract signals, Holdings, manual order entry, and blind-box experiences.
* Added insurance renewal replacement support to the purchase API.
* Added margin-adjustment ledger details and transaction-hash backfilling.
* Unified liquidation when account equity is less than or equal to maintenance margin. Aligned precise liquidation-price boundaries.
* Anchored insured opening quotes and execution to the same mark price. This reduces quote-snapshot differences.
* Fixed a 404 response for zero funding rates, renewal metadata, and profit-insurance payout routes.
* Flattened policy-list responses and removed redundant private endpoints with public replacements.
{% endupdate %}

{% update date="2026-05-17" %}
## 1.0.3.1

* Fixed an issue that blocked explicit full closes.
* Improved risk-control message propagation for better cross-service consistency.
* Linked profit-insurance take-profit to position protection and fixed WebSocket liquidity-index member conflicts.
{% endupdate %}

{% update date="2026-05-14" %}
## 1.0.3

* Added an opening execution-price model with base slippage and price impact.
* Added public position queries and 4-hour and 1-week candlestick intervals.
* Added a complete market page, charts, asset information, batch position adjustment and closing, a notification center, and position sharing.
* Added real-time notifications for TP, SL, liquidation, insurance, funding fees, and wallet changes.
* Added occupied funds to Explorer account summaries and multilingual names for trading pairs.
* Added a volatility-data pipeline and a platform account for bankruptcy-risk margin.
* Released margin proportionally on partial closes. Partial closes are blocked when an active policy exists.
* Fixed expired policies blocking new purchases and incorrect event types when manual closes triggered liquidation.
* Fixed profit-insurance funding-fee collection and liquidation boundaries in Explorer.
* Migrated user sessions to reduce browser-storage token exposure.
{% endupdate %}

{% update date="2026-05-07" %}
## 1.0.2

* Added a public deposit-address endpoint.
* Added mobile support, insurance queries and chat insurance cards, guest chat, and initial PWA assets.
* Requoted insured openings using persisted margin and rechecked the premium cap.
{% endupdate %}

{% update date="2026-04-29" %}
## 1.0.1

* Added order forms, floating order windows, main-account deposits and withdrawals, and balance refreshes after transfers.
* Added insurance position-reduction prompts, message badges, and social-login fixes.
* Fixed insurance-payout formulas and minimum-payout validation.
* Fixed withdrawal transaction-hash semantics and funding-rate reads in Explorer.
{% endupdate %}

{% update date="2026-04-20" %}
## 1.0.0

* Released perpetual trading, Zero Loss Insurance, and Double Profit Insurance quotes, purchases, policies, and payout previews.
* Released a weighted multi-source Oracle using Binance, OKX, Bybit, Bitget, and Hyperliquid.
* Added APIs for cancelling TP/SL and querying policy history across multiple addresses.
* Made leverage ranges configurable per trading pair. Removed the global 100× limit.
* Added support for zero opening and closing fees. Improved minimum margin, funding fees, and deposit confirmation flows.
{% endupdate %}
{% endupdates %}
