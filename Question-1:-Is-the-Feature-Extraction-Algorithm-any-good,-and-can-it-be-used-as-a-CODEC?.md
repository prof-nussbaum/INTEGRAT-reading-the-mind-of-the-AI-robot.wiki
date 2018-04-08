One critical aspect of reading the robot mind is to see if the data the robot received for training was good data. The training data is an integral part of its decision-making. If the data is compromised (whether or not this is intentional) so too can the decision making abilities of the robot AI. 

How can we possibly determine if the data itself is good? Since the data is, in this current day and age, big data, we usually perform a feature extraction step - where only the salient features from the data are extracted and used by the AI. This feature extraction may introduce additional More specifically, how can we determine if the feature vectors presented to the robot AI for training are of good quality?

Of special interest in recent news stories is whether or not the AI training data contains the prejudices and/or biases of the researchers. Scientific research, and therefore AI development, must actively reject bias. As a educational anecdote, we need only look at the Nazi themed research which attempted to correlate intelligence to "skull dimensions" - with a thinly veiled research bias towards proving a superior race and gender. A researcher seeking to justify their bias may intentionally or unintentionally skew the data - and the AI will learn these biases and not the reality of the natural world. The decisions made by the AI will therefore be compromised.

INTEGRAT, back in the 1990's, presented a number of unique, novel, and non-obvious techniques to answer the question "IS THE FEATURE EXTRACTION ALGORITHM GOOD?" which were summarized in US Patent 5809462. The basic premise was that an expert human decision maker (in that particular field)should be able to perform their decision making based on the extracted features alone. Additionally, features extracted from similarly classified data should be more similar to each other than features from differently classified data. In this way AI distance measures can hope to achieve a good training result.

Visualization was used to quickly discern similarity in many-dimension space. Feature numerical values are represented as ordered vectors drawn in false-colors and shown with rows representing the same vector dimension, and columns representing the same vector data sample. Columns of vectors are placed side by side and visually compared - sometimes comparing similarly classified data, and sometimes comparing differently classified data.

For example, in Figure 5 below, the AI developer would be looking for visual similarity between vectors from the same classification, and differences between vectors of different classifications. If thin vertical slices represent moments in time (or training / testing samples) then clearly some bear greater similarity than others do. If this presents a consistent problem, then the feature extraction algorithm may need to be changed, or the set of examples used for training may have to be limited to those whose features are more consistent.

![Figure 5 - Vector Visualization](https://github.com/prof-nussbaum/INTEGRAT-reading-the-mind-of-the-AI-robot/blob/master/Demonstration%20and%20Instructions/VISUAL5.BMP)
Figure 5

The INTEGRAT patent goes beyond visualization and examines the possibility of the feature extraction algorithm being used as a CODEC. In other words, if we can encode the important aspects of raw data into a more salient set of features, then it is it often possible to decode those feature vectors back into some raw data form. If it is possible, can the human expert then use that decoded data to correctly perform classification? 

For example, if a variety of features of an electrocardiogram (EKG/ECG heart monitor) are being used to determine if a patient is having a heart attack, then there must be a feature extraction algorithm which encodes the raw EKG data into the important features (shapes, dimensions, and variations of heart rhythms). Those features should be able to be displayed as false-color vectors, and there should be a clear distinction between differently classified data (and a clear similarity between similarly classified data). This encompasses the visualization aspects. Using the same example for EKG and the CODEC test for good data, if the extracted EKG features are converted back into a raw heart rhythm signal (albeit possibly simplified due to losses in the feature extraction algorithms) then the human expert should be able to examine those decoded EKG graphs (or perhaps, stethoscope audio of the beating heart) and still tell when the patient was having a heart attack.

If the expert can't tell, then the quality of the extracted features is called into question.

[https://github.com/prof-nussbaum/INTEGRAT-reading-the-mind-of-the-AI-robot/wiki](Wiki Home Page)

Additional details as described in the aforementioned patent:

All AI systems train on data from the real world gathered by sensors, but before the data can make it to the AI, it must be digitized and important features must be extracted (sometimes called data transformation). INTEGRAT allows a human expert to determine if the features extracted are suitable to train a robot to identify the correct decision.

Independent Claim 1 – Provide a friendly user interface to present the features to the eyes and ears of the human expert to see if they can make the correct decisions based on the transformation features alone.

Independent Claim 14 – Use that same user interface to let the human expert make sure that the data used to train one possible decision all seem similar to each other, and different from data which should yield different decisions.

Independent Claim 25 – Let the human expert see if the features contain enough information to be used as a codec. In other words, if we can transform the original data into a set of features, we should be able to create original data (somewhat distorted and simplified perhaps) from the features – with sufficient information for a human expert to use that to identify the correct decision.

INTEGRAT software demonstrates this using a phoneme recognition example. This eliminates the need for the AI researcher to find a human expert to work with (such as a medical specialist trained in EKG analysis) because humans who are fluent in understanding a spoken language dialect are by definition also human experts in phoneme recognition for that language dialect.