## Arsenal Controller

### Create Weapon
Creates the weapon specified by the arguments
```javascript
const weapon = arsenalController.createWeapon({ type, id });
```

| Property | Data Type | Required? | Description |
| --- | --- | --- | --- |
| type | WeaponType | Required | The type of the weapon to create |
| id | any (string) | Optional | ID of the weapon. If not specified, a UUID will be created |


