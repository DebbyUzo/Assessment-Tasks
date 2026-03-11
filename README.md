# Assessment-Tasks
Task 1: Unit Testing: Validate the logic of the calculateCartTotal function, covering successful calculations, discounts, and expected errors.
Task 2: API Testing: Mocking the response object.
Task 3 & 4: README.md Content:

Task 3: Login System Test Cases (10 Scenarios)
Valid Login: User enters correct username and password.

Invalid Password: User enters correct username but wrong password.

Non-existent User: User enters a username that isn't in the database.

Empty Fields: User attempts to login with blank fields.

SQL Injection: Entering ' OR 1=1 -- in fields to check for input sanitization.

Account Locking: Verify account locks after 5 failed attempts.

Password Masking: Ensure characters appear as dots/asterisks.

Case Sensitivity: Verify that "Password123" is different from "password123".

Session Persistence: Verify user stays logged in after a page refresh.

Unauthorized Access: Verify that navigating directly to /dashboard while logged out redirects to login.

Task 4: Debugging AnalysisWhy the test fails:The test fails because of how the discount logic is applied in cart.js.Calculated Total: $(10 \times 2) + (5 \times 3) = 35$.Discounted Amount: $35 - (35 \times 0.1) = 35 - 3.5 = 31.5$.The Problem: The test expectation was toBe(22.5). This value was likely calculated by someone assuming the discount only applied to the first item or a lower base price, but the logic correctly applies it to the entire sum.
Correct Test:
test("calculates cart total correctly", () => {
  const items = [
    { price: 10, quantity: 2 },
    { price: 5, quantity: 3 }
  ];

  // Total is 35. 10% discount is 3.5. 35 - 3.5 = 31.5
  expect(calculateCartTotal(items, 0.1)).toBe(31.5); 
});
