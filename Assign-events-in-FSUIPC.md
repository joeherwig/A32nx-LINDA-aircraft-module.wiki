
# Assign events in FSUIPC
that might come in handy, for instance in case you want to use a potentiometer for the MFD Range or the ADIRS switches instead of multi-position switches.

First enter the `Assignments / Axes` setting within FSUIPC

![[https://raw.githubusercontent.com/wiki/joeherwig/A32nx-LINDA-aircraft-module/img/FSUIPC_2_move_axes_from.png]]

1. Then follow move the desired axis (and move back to the start-position of the range)
2. Click on the `From` button to lock that start-position

![[https://raw.githubusercontent.com/wiki/joeherwig/A32nx-LINDA-aircraft-module/img/FSUIPC_2_move_axes_from.png]]

3. Move again the axis and whatch out for the change in the `in` field of the range block.
4. Click on the `To` button to lock the end value for the first range.

![[https://raw.githubusercontent.com/wiki/joeherwig/A32nx-LINDA-aircraft-module/img/FSUIPC_3_move_axes_to.png]]

5. Now you can activate the checkbox to define a range
6. Select from the event-list the desired function
7. and assign the value that should be sent, when the range is entered.

Remark: The `Up` button means, that the event is only fired, when the value is increased into the defined range, while `Down` means that the event is fired, when the range is entered from higher values. I want to work it bi-directional which is why i keep both directions active.

![[https://raw.githubusercontent.com/wiki/joeherwig/A32nx-LINDA-aircraft-module/img/FSUIPC_4_assign_function+parameter.png]]

8. Use the `^` button to create the next range definition
9. define `From` value
10. move the axes and set the `To` value
11. activate 
12. and select the eventjust proceed as before
13. ensure that you provide the right value which you want to set within the range 2.

![[https://raw.githubusercontent.com/wiki/joeherwig/A32nx-LINDA-aircraft-module/img/FSUIPC_5_assign_range_2.png]]

The same we're doing for the 3rd range and finish by clicking the `OK` button.

![[https://raw.githubusercontent.com/wiki/joeherwig/A32nx-LINDA-aircraft-module/img/FSUIPC_6_assign_range_3_end.png]]