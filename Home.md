## Team Name: TheModelUsers
### Group members: 
1. Jelle Deelstra
2. Leonidas Zotos
3. Luka Franssen
4. Amitoj Battu


## Idea (modifications to SlimStampen)

- Main idea: Using continuous instead of binary feedback. We are trying this in two different ways; in the back-end by updating the activation of items in memory and on the front-en by giving continuous instead of binary feedback for answers.

- Sub idea 1: Show the correctness of the word using colours -> (Green = correct letter correct place, Yellow = correct letter wrong place, Red = wrong letter) -> Independent Variable 1
![Wordle feedback](https://www.gannett-cdn.com/presto/2022/01/07/USAT/138e4a71-4d3c-47e0-a514-1c41145ae8cc-Screenshot_2022-01-07_142746.png?crop=498,281,x0,y93&width=500)

- Sub idea 2: Update the activation function using by incorporating the normalized Levenshtein Distance. -> Independent Variable 2

## Experimental design

Learning items: African Countries & Capitals

Condition 1: Default slim stampen

Condition 2: Slim stampen with activation reinforcement based on a continuous value for correctness. This value will be the distance to the correct answer as measured by the normalized Levenshtein Distance.

Condition 3: Default Slim stampen with Coloured letters that reflect the (partial) correctness of items in a (similar to Wordle). 

Condition 4: Slim stampen with modified activation reinforcement + coloured letters (combined conditions 3 & 4)

### Methods
Expected number of subjects: ~12. Subjects will perform a 20-minute study session where they will study African countries and their capitals. African countries were chosen as their capitals are generally not known. The interface and the mechanism for presenting study items will be dependent of the condition the subject is in. We will measure how many words subjects were able to learn at the end of the 20 minute session, a word is seen as learned when the lower boundary of the activation function is above a certain threshold (0.25). The average number of words learned will be compared between conditions, we are particularly interested in comparing condition 1 to condition 2 and 3. Condition 4 is added in case both modifications turn out to have a positive effect on learning.

### Expectations
We expect subjects in condition 3 to be able to learn more words per study session than subjects in condition 1 because motivation is higher for subjects in condition 3. For partially correct answers, the feedback from default SlimStampen could stimulate the motivation of learners less than gradual feedback using colours due to the visualization of progress (**add source**).

We expect subjects in condition 2 to also be able to learn more words per study session than subjects in condition 1 because we believe that due to spreading activation, partially correct answers also reinforce retention of items after they are fully learned. Therefore, the more gradual reinforcement of the activation of items by using a continuous value for correctness better reflects the real world memory system than using a binary value for correctness. 

## To-do:

- Distance to right answer -> 0-1 -> Levenshtein Distance (https://stackoverflow.com/questions/45783385/normalizing-the-edit-distance) -> Leo
- Base the positive reinforcement of the activation on the distance -> Levenshtein Distance & convert it to range(0,1) -> Leo
- Design user interface with colours for correct/incorrect letters -> Battu
- Design an experiment in opensesame and save data in useful format -> Luca 
- Define measurements & expectations of experiment -> Jelle - Done

## Sources:
* Why Colour coded feedback is good: https://arrow.tudublin.ie/ijap/vol9/iss1/2/
* Pass/fail grading leads to self-regulated learning: https://link.springer.com/article/10.1007/s10459-009-9211-1
* Influence of Pass/Fail and Discretionary Grading on Learning: https://sherrimelrosepublications.pressbooks.com/chapter/pass-fail-and-discretionary-grading-a-snapshot-of-their-influences-on-learning/
* Performance based feedback increases dopamine output: https://www.emerald.com/insight/content/doi/10.1108/S0749-742320160000019015/full/html
* General feedback improves learning: https://psycnet.apa.org/doiLanding?doi=10.1037%2F0278-7393.31.1.3

source: https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1469-8986.1974.tb01127.x 
source: https://psycnet.apa.org/doiLanding?doi=10.1037%2F0278-7393.31.1.3