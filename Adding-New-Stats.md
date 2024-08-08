Stat #1: X position of joints
- edit autogaita_dlc.py so that individual file processing has the joint: 
    - def compute_average_and_std_data() edit so that normalised_steps_data x cols are passed to average_data (comment out the skip part)
    - copy & edit plot_joint_y_by_average_SC so that it is plot_joint_x_by_average_SC
    - call plot_joint_x_by_average_SC in plot_results()
- to compare between groups: must run DLC GaitA on all files again to make sure this column is added
- edit autogaita_group.py
    - under def avg_and_std must remove col.endswith("x")
- feel like a wizard

<img src="https://github.com/user-attachments/assets/2bfeb5d5-ed3a-4727-9fdc-acf0187488a8" width="200" height="200">

from: https://static.wikia.nocookie.net/disney/images/e/ee/Merlin_Sword_in_the_Stone.jpeg/revision/latest?cb=20190201105709 



More Generalized Version I have not actually done: 
1) add stat column to all_steps_data via norm_y_and_add_features_to_one_step()
    - this usually does it step by step
2) ensure it is passed to normalised_steps_data
3) make sure it gets passed to average_data
4) write plotting function, see plot_joint_y_by_average_SC() for example
5) call plotting function in plot_results()