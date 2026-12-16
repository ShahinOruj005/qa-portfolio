
# Test Cases – Shopping Cart

**Project:** Practice Shop  
**Module:** Shopping Cart  
**Tester:** QA Student  
**Test Type:** Functional Testing

---

## TC-001: Add product to cart

**Preconditions:**
- User opens Practice Shop.
- Product list is available.

**Test Steps:**
1. Open the product catalog.
2. Select a product.
3. Click Add to Cart.
4. Open the shopping cart.

**Test Data:**
- Product: Any available product.

**Expected Result:**
- Product should be added to the cart.
- Cart quantity should increase by 1.

**Priority:** High

---

## TC-002: Add multiple products to cart

**Preconditions:**
- Product catalog is available.

**Test Steps:**
1. Open the product catalog.
2. Add the first product to the cart.
3. Add a second product to the cart.
4. Open the shopping cart.

**Expected Result:**
- Both products should appear in the cart.
- Each product should have the correct quantity.

**Priority:** High

---

## TC-003: Remove product from cart

**Preconditions:**
- At least one product is already in the cart.

**Test Steps:**
1. Open the shopping cart.
2. Select a product.
3. Click Remove.
4. Check the cart contents.

**Expected Result:**
- Selected product should be removed.
- Cart total should be recalculated.

**Priority:** Medium

---

## TC-004: Update product quantity

**Preconditions:**
- At least one product is in the cart.

**Test Steps:**
1. Open the shopping cart.
2. Increase the product quantity.
3. Check the product subtotal.
4. Check the cart total.

**Expected Result:**
- Product quantity should be updated.
- Subtotal and total should be recalculated correctly.

**Priority:** High

---

## TC-005: Verify empty cart

**Preconditions:**
- Shopping cart is empty.

**Test Steps:**
1. Open the shopping cart.
2. Observe the page.

**Expected Result:**
- Empty cart message should be displayed.
- Checkout should not proceed without products.

**Priority:** Medium

