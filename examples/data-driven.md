# Data-Driven API Testing

## Pattern
Store test data in JSON/CSV and iterate.

## Example (Cypress)
```js
const cases = require('../fixtures/users.json')

cases.forEach((user) => {
  it(`creates user ${user.email}`, () => {
    cy.request('POST', '/users', user).then((res) => {
      expect(res.status).to.eq(201)
    })
  })
})
```
