## Feature : pagination
As a SNUBot user who want to navigate through many many articles
I want to navigate easily
So that I can navigate through many articles easily.

### Button
* Pagination
> - id: `board-pagination`
> - action: change `searchOption.currentPageNumber` as selected and `fetch`

### Acceptance test:
1. user enters SNUBot community `all` or `hot` board. default pagination is `1`
2. user clicks one of `board-pagination`
3. user can see specified page of the board.