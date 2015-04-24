### How to open a View or a Form at application start ###

if you want that at application start a View or a Form appears already opened, you have to customize your homeView

for example [HelloKitto](HelloKitto) starts with Girls and Dolls views opened:

```yaml
# view home.yalm

CenterView:
  Controller: TabPanel
    Border: True
    SubViews:
      View: Girls
      View: Dolls
```