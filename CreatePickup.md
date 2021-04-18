constructor
> let Pickup = server.createPickup (model, world, quantity, pos x, pos y, pos z, alpha, automatic);

* Pickup.isStreamedForPlayer ([Instance](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player));
* Pickup.setAutomaticTimer (Integer);
* Pickup.getAutomaticTimer ();
* Pickup.setAlpha (Integer);
* Pickup.getWorld ();
* Pickup.getPosition ();
* Pickup.getAlpha ();
* Pickup.setAutomatic (Boolean);
* Pickup.getQuantity ();
* Pickup.setOption (arg0, arg1);
* Pickup.setWorld (Integer);
* Pickup.refresh ();
* Pickup.isAutomatic ();
* Pickup.setPosition (Pos x, Pos y, Pos z);
* Pickup.getModel ();
* Pickup.delete: function ( )

>Example:

[server](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Server).createPickup (400, [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getWorld (), 1,  [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getPosition().x, [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getPosition().y, [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getPosition().z, 50, false);