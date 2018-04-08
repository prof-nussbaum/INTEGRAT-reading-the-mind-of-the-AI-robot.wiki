In using INTEGRAT as a training tool, we see that AI researchers can read the mind of the robot - to go beyond simple analysis of correct and incorrect decision making and look into factors such as:

The quality of the data presented to the robot AI - as measured by the AI researcher and human experts in the subject matter.

The quality of the feature extraction algorithm used to present the data to the robot AI - as measured by the AI researcher and human experts in the subject matter.

The quality of the training set of data as a whole - as measured by the AI researcher and human experts in the subject matter.

The quality of the automated entirety of the algorithm, including automated segmentation of raw data into classifiable chunks - as measured by the AI researcher and human experts in the subject matter.

It is with regard to this last item, segmentation, that a problem was found by the researcher who developed INTEGRAT. Sometimes the data is coming in very densely packed, in such a way that it is not easy to have a good automated segmentation algorithm that splits between one class of data and another. 

In a common example, the human expert may say "this example could be classified as A or as B" or in another common example, the human expert may say "this example shows a good transition between class A and class B." These examples are often chosen to be removed from the training set by the researcher, so as not to "poison" the data presented to the AI - but this also skews the performance measures of the resulting AI algorithm (should these examples be left out of the testing data?)

For this reason, INTEGRAT proposed a novel and non-obvious method to include these "multiply classified" examples into the training data set, and also present multiple classifications during testing and field use of the robot, as described in the US Patent 5864803.

[Wiki Home Page](https://github.com/prof-nussbaum/INTEGRAT-reading-the-mind-of-the-AI-robot/wiki)

Patent 5864803 answers the question: HOW CAN WE ASSIGN MORE THAN ONE CORRECT CLASSIFICATION WHEN EXPERTS CANNOT AGREE?

Because data sets can be very large and continuously streaming in from many sources, AI robot creators will chop up the data into segments that can be presented to identify a decision. Sometimes different human experts will see the same data segment and identify different decisions. Similarly, sometimes a human expert will examine one data segment and come up with two possible decisions, each of which are valid. INTEGRAT accounts for this situation in all stages of the creation and testing of the data and the AI robot.

Independent Claims 1 and 6 - Provide a friendly user interface to present data segments to the human expert and let them change the segmentation algorithm, or manually change a segment, if it could yield more than one decision.

Independent Claims 13, 17, and 20 – Provide a mechanism whereby multiple “correct” decisions can be assigned to one data segment, as well as AI training algorithms to support this ambiguity. Finally, allow the AI robot to come up with a single “best” decision when presented with ambiguous data, while also alerting users to “second best” decisions, and so on.
