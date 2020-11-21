**Sprint goal:** Articulate what should be delivered at the end of the Sprint.

**Product log:** This is the log of all tasks and features.

**Member task:** The Sprint task for each member is recorded.

**Scrum record:** A sentence or two recording each member&#39;s accomplishments, concerns, and roadblocks since last scrum meeting.

# Sprint Info

**Sprint goals:**

- Acquire dataset
- Identify Juniper trees from Images
- Research NNs and similar problems

**Product log:**

- Identify trees using NN
- Identify trees using image processing

**Member tasks:**

| Nathanael | Caulin | Alexander |
| --- | --- | --- |
| Identify dataset | Identify dataset | Identify dataset |
| Look at 1 research paper | Look at 1 research paper | Look at 1 research paper |
| Identify dataset and download images | Identify dataset and download images | Identify dataset and download images |
| Get familiar with pytorch | Data entry program for training data | image processing method to identify trees |
| Make nn to identify trees |


**Scrum record:**

|| dates | Nathanael | Caulin | Alexander |
| --- | --- | --- | --- | --- |
| [Meeting 1 (Bogdan)](https://drive.google.com/file/d/1YBCYBmA7Mfgno0BrhTZ81xMRSRltZJqA/view?usp=sharing) | 10/20 | Getting the right dataset is going to be a big challenge | I&#39;m not sure how good the data will be. | Worried about file format of data |
| Meeting 1 (Rogen) | 10/26 | Size of the dataset is going to be a problem. | We don&#39;t have enough data currently. | Worried about resolution of data |
| [Meeting 2 (Bogdan)](https://drive.google.com/file/d/1ZIo9kRkDdJjJYJAslqMW9DuAXd6bTgGU/view?usp=sharing) | 10/27 | Got dataset, and need a way to find the time of day that the photo was taken. | Got dataset. We don&#39;t know when photos are taken | Got dataset, we require time of day for shadow analysis |
| Meeting 2 (Rogen) | 11/2 | Team read several research papers, need to ask Bogdan what he thinks about them. | Found research papers and went over them | Analyzed research papers for valuable methods |
| Meeting 3(bogdan) | 11/3 | Research paper was only slightly relevant. Concern is that making test nn will be fairly difficult. Also got in contact with the other Bogdan groups. | Contacted other groups. Compared research paper with our project and found a few similarities. | Research paper was somewhat promising, we were able to connect with another, similar, group. |
| Meeting 3 rogen | 11/09 | Completed test nn, now need to apply it to project. | Neural network tests going well. | Started on image analysis |
| Extra meeting | 11/09 | Clarified some sprint tasks and changed sprint goal from locating trees to purely identifying them | Rearranged our goals to have simpler and less time consuming goals. | Modified goals for sprint |
| Meeting4 (bogdan) | 11/10 | Clarified accessing and editing data from dataset. | Got better idea of how dataset works | Looked at various aspects of dataset |
| Meeting 4(rogen) | 11/16 | Made ½ of data entry program and modified nn to work with the project | Helped work with neural network and its application to the project | Identified correct HSV values for tree canopy |
| Extra meeting | 11/16 | Clarified sprint tasks and made goals for presentation. | Got better idea on what to accomplish for sprint | Clarified sprint goals, clarified presentation |
| Meeting 5 (bogdan) | 11/17 | Resolution of images for nn is very low which may be a problem. Potential solution is to use multiple classes of objects for an image to be. | Images of trees were very pixelated making it hard to collect data. Bogdan discusses potential ways around this. | Talked about resolution challenges, Bogdan assured us that this was somewhat normal and our methods would work anyway |
| Extra meeting | 11/19 | Completed nn for identifying trees | Tree identification is flawed but working. | Tree canopies are found in image with some small noise from bushes |


# Sprint 1 Review

Overall, we would consider Sprint 1 to be a great success. Our goals for this sprint changed many times throughout the term. When we were given this project we had very little knowledge about machine learning or forestry, so coming up with proper goals with this lack of knowledge was difficult. Our first idea was to be able to identify the coordinates of the trees in a given image in our first sprint, but this led to some complications. Due to the lack of pre-existing code and the difficulty this would be for a machine learning algorithm we determined that this goal would be unrealistic within the time frame. Instead we decided to change our goal to focus firstly on the research of tree identification and machine learning, as well as smaller identification goals. Our sprint goal was now to develop a program that can split an image into blocks and identify if a tree was in this block. This identification would be rudimentary at best for now as we need more time to develop our neural network and program. We were able to accomplish this goal within the allotted time. 
