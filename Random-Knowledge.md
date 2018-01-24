Page to document any random Valkyrie related knowledge that doesn't fit into any other page.

### Purposefully fault a joint
For example, to fault the right arm J5, run the following command on Link:
```bash
turboStream -c right_arm -n j5 config
```
The joint should show up faulted on ui_builder and able to be manually rotated if desired.

### Running SCS headless
To run SCS headless, specify `-d` in the command line arguments for `ValkyrieROSAPISimulator.java`.

To accomplish this in Eclipse, navigate to the `Run Configurations` for the `ValkyrieROSAPISimulator`and go to the `Arguments` tab (it's the second tab) and in the `Program Arguments` box enter in: -d.

* Note: You'll need to run robot_description (`rosrun numl_val_bringup robot_description.launch`) to get the TF tree.

### Reset the Joint Effort
On Link, navigate to `val_description` (located in `val_ws`) and do a `git reset --hard` then re-build the workspace.

Also, on Link, navigate to `valkyrie` and in the `ValkyrieJointTorqueOffsets.xml` reset the appropriate offsets to 0.

### Slightly Move a Joint
Sends current to a single joint to slightly move it. For example, to  send current to the left leg J1, run the following command on Link:
```
JointCmd /pelvis/left_leg_j1 current -a 3 -s
```