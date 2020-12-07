There are 4 battery parameters that you can change in the desktop program. They are not harmful but can lead to a non working DPV.
* ***Minimum input voltage*** : if you apply a voltage below this value, the controller won't start. **PLEASE DO NOT CHANGE**
* ***Maximum input voltage*** : if you apply a voltage above this value, the controller won't turn on the motor. Typical values for different battery types can be found at the end of this document. This parameter is made to protect you motor.
* ***Battery cut-off start*** : this is the value where the controller will start to limit the power sent to the motor. It depends on the battery type, battery age, battery capacity and your level of conservatism. To disable this feature, put 0.
* ***Battery cut-off end*** : this is the value where the controller will stop powering the motor. It is made to protect the battery (even if the battery has a built-in management circuit). This parameter depends on the battery type.

For a NiMh battery, is is recommend not to go below 1V per element. So for a Sierra 20V is the limit, for a Cuda it will be 35V.

For a Lithium battery,  

| Battery Type | Min. voltage | Max. voltage | Cut-off start | Cut-off end |
| ------ | ----------- | ----------- | ----------- | ----------- |
| Li 36V   | 0 | 0 | 0 | 0 |