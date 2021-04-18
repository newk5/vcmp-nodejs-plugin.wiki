Constructor
> let Object = server.createObject (model, world, pos x, pos y, pos z, alpha);

* Object.delete ();
* Object.setShotReportEnabled (Boolean)
* Object.isShotReportEnabled ();
* Object.isTouchedReportEnabled ();
* Object.isStreamedForPlayer ([Instance](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player));
* Object.setTouchedReportEnabled (Boolean);
* Object.moveBy (arg0, arg1, arg2, arg3);
* Object.setAlpha ( arg0, arg1 )
* Object.getAlpha ();
* Object.getPosition ();
* Object.rotateByEuler ( arg0, arg1, arg2, arg3 );
* Object.getRotation ();
* Object.moveTo ( arg0, arg1, arg2, arg3 );
* Object.setWorld (Integer);
* Object.setPosition ( arg0, arg1, arg2 );
* Object.getModel ();
* Object.getWorld ();
* Object.rotateToEuler ( arg0, arg1, arg2, arg3 );
* Object.rotateBy ( arg0, arg1, arg2, arg3, arg4 );
* Object.rotateTo ( arg0, arg1, arg2, arg3, arg4 );
* Object.getRotationEuler ();
* Object.getId ();
* Object.print ();

>Example

[server](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Server).createObject(334, [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getWorld (), [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getPosition().x, [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getPosition().y, [player](https://github.com/newk5/vcmp-nodejs-plugin/wiki/Player).getPosition().z, 100);