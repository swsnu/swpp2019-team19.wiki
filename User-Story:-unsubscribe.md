## Feature : unsubscribe
As a SNUBot user who are not interested in the service anymore
I want to unsubscribe SNUBot
So that I can delete my personal information on SNUBot server.

### Button
* Unsubscribe button
> - id: `unsubscribe-button`
> - label: `Unsubscribe`
> - action: show `double-check-modal`

* Confirm modal
> - id: `double-check-modal`
> - button: `confirm-button`
> - button: `refute-button`

* Confirm button
> - id: `confirm-button`
> - action: inform backend that user wants to unsubscribe

* Refute button
> - id: `refute-button`
> - action: hide `double-check-modal`


### Acceptance test:
#### 1: unsubscribe and then confirm
1. at `account` page, user can see new `unsubscribe-button`.
2. user clicks `unsubscribe-button`
3. `double-check-modal` shows up
4. user clicks `confirm-button`
5. user is redirected to `signin` page

#### 2: unsubscribe and then refute
1. at `account` page, user can see new `unsubscribe-button`.
2. user clicks `unsubscribe-button`
3. `double-check-modal` shows up
4. user clicks `refute-button`
5. user stays at `account` page
