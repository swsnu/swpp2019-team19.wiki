## Feature : tag filtering
As a SNUBot user who want to know status of teaching process  
I want to check SNUBot's learning status on suggestion posts, whether it is not-checked / working / done / rejected  
So that I can participate more or feel confidence on teaching process  

### Form Fields
* Filter suggestions
> - id: `filter-suggestions`
> - field type: `unorderd list`
> - field options: `All`, `Normal`, `Working`, `Done`, `Rejected`
> - default value: `All`

### Acceptance test:
1. at `main board`, user can see `filter-suggestions`, whose default selection is `All` and user can see `All` suggestions.
2. if user clicks `Done`, one of `filter-suggestions`, user can see only `Done` suggestions.
3. if user clicks `Working`, one of `filter-suggestions`, user can see only `Working` suggestions.
4. if user clicks `Rejected`, one of `filter-suggestions`, user can see only `Rejected` suggestions.
5. if user clicks `Normal`, one of `filter-suggestions`, user can see only `Normal` suggestions.
6. if user clicks `All`, one of `filter-suggestions`, user can see `All` suggestions.