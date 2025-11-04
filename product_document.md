#### 10 automatable test cases for practicesoftwaretesting.com. 

Below are 10 concrete, automation-ready test cases with clear steps, expected results, and Playwright-friendly notes (selectors, network-intercept ideas, and assertions). Use these directly in Playwright + TypeScript tests or convert to your preferred framework.

1) Sign-up (happy path)

**Purpose**: Verify new user can register.
**Precondition**: Test account email not registered.
**Steps**:
-   Open /auth/register.
-   Fill required fields: name, email, password, confirm password.
-   Submit form.

**Expected result**: Registration completes, user redirected to dashboard or /auth/login with success message; new user record created.

2) Login / Session persistence

**Purpose**: Confirm login works and session persists across pages.
**Precondition**: Valid user exists.
**Steps**:
-   Open /auth/login.
-   Provide valid credentials and submit.
-   Navigate to / and /account pages.
-   Refresh page.

**Expected result**: User is authenticated, protected pages accessible, session cookie persists after refresh.
Automation notes:

> Assert cookie session or JWT present (context.cookies()), or check localStorage.

3) Product search returns relevant results

**Purpose**: Verify search functionality returns matching products.
**Precondition**: Site has products (e.g., “Long Nose Pliers”).
**Steps**:
-   Visit home page.
-   Type pliers into search box and submit.
-   Wait for results list.

**Expected result**: Results contain product cards whose title or description includes pliers.

4) Product detail page and image loading

**Purpose**: Validate product detail shows title, price, description, and image placeholder when missing.
**Precondition**: Click a product card.
**Steps**:
-   Open a product URL (e.g., /product/<id>).
-   Verify title, price, description visible.
-   Check product image exists; simulate image load failure.

**Expected result**: Title/price/description render; when image fails, placeholder or alt text appears.

5) Add to Cart and cart totals

**Purpose**: Ensure adding items updates cart and totals correctly.
**Precondition**: User on product page.
**Steps**:
-   Click Add to cart on a product page.
-   Open cart (header cart icon).
-   Increase quantity to 2.

**Expected result**: Cart shows product, correct quantity, and total price = unit price × quantity.

6) Checkout (guest happy path)

**Purpose**: Validate checkout flow for guest user.
**Precondition**: Cart has at least one item.
**Steps**:
-   Go to /checkout.
-   Fill name, email, shipping address, payment details (use test card or mock).
-   Submit order.

**Expected result**: Order confirmation page appears with order id and summary; HTTP 200/201 for order endpoint.
Automation notes:

Intercept payment API to avoid real transactions: page.route('**/payments/**', route => route.fulfill({ status: 200, body: JSON.stringify({ status: "ok" }) })).

Assert order creation call payload contains cart items and shipping address.

7) Coupon / Discount application

**Purpose**: Verify coupon code calculation and validation messages.
**Precondition**: Cart populated. Coupon code PROMO10 available.
**Steps**:
-   In cart/checkout, apply coupon PROMO10.
-   Observe price change and any validation messaging.

**Expected result**: Discount applied to subtotal, displayed discount line, final total reduced accordingly; invalid coupon shows an error.

**Automation notes**:
-   Intercept /api/coupons/validate and simulate valid/invalid responses to test both branches.
-   Assert total == subtotal - discount.

8) Responsive layout: mobile breakpoint checks

**Purpose**: Verify critical flows work on mobile widths.
**Precondition**: None.
**Steps**:
-   Emulate mobile viewport (e.g., iPhone 12).
-   Open home, open menu, search, add item to cart, proceed to checkout.

**Expected result**: No layout breakage, menu accessible, all interactions functional.

**Automation notes**:
-   Use Playwright devices: context = await browser.newContext({ ...devices['iPhone 12'] }).
-   Assert elements not overlapping, important buttons visible and clickable.

10) Accessibility smoke: ARIA and keyboard navigation

**Purpose**: Quick checks for basic accessibility features.
**Precondition**: None.
**Steps**:
-   Tab through header to reach search and cart.
-   Verify interactive elements have aria-label or visible accessible names.
-   Run an automated axe-core check (or Playwright accessibility.snapshot()).

**Expected result**: No critical a11y violations (e.g., missing alt on images, missing labels for form fields).

**Automation notes**:
-   Use await page.accessibility.snapshot() and assert important nodes exist.
-   Integrate axe-core with Playwright to assert zero critical violations.