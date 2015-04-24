## How to define a "has many" reference between models ##

Please refer to [here](Models) for general informations about models.

If you define an "has many" reference between models you are creating a Master/Detail relationship. You have to operate in both master and detail model:

- Master model: define the `DetailReferences` node listing details references
- Detail model: define a reference field that points back to the master model.


Example from [HelloKitto](HelloKitto):

```yaml
# model Party.yaml
ModelName: Party
...
DetailReferences:
  Invitations: Invitation

# model Invitation.yaml
ModelName: Invitation
Fields:
...
  Party: Reference(Party) not null
    Fields:
      Party_Id:
```

In order to render the master/detail relationships between data you have to define the `MainTable/DetailTables` node in the view as following:

```yaml
# view parties
Type: Data
...
MainTable:
  Model: Party
.......
  DetailTables:
    Controller:
      # Tabs/Popup/Bottom. Default = Tabs.
      Style: Bottom
        Height: 250
    Table:
      Model: Invitation
      Fields:
        Invitation_Id:
        Party:
          IsVisible: False
        Invitee:
        Accepted:
```

![MasterDetailBottom.PNG](https://github.com/nandod/kitto/blob/wiki/MasterDetailBottom.PNG)