### How to create search filters ###

Please refer to [here](Views) for general information about views.

#### ViewBuilder ####
If you use ViewBuilder to create a view, Kitto generates a form with a generic search fild covering all strings.

Example in [Taskitto](Taskitto):
```yaml
# View MainMenu.yaml
Type: Tree
Folder: Tables
  View: Employees
  View: Build AutoList
    Model: OPERATOR_ROLE
    DisplayLabel: Operator Roles
```
![BuildInFilter.png](https://github.com/EtheaDev/kitto2/wiki/images/BuildInFilter.png)


### Filters in List Controller  ###

Please refer to [here](List#filters) for information about Filters and Filter layouts.