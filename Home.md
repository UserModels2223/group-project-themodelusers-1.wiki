## Team Name: TheModelUsers
### Group members: 
1. Jelle Deelstra
2. Leonidas Zotos
3. Luka Franssen
4. Amitoj Battu


## Learning items: Countries & Capitals

- Main idea: Using continuous instead of binary feedback. We are trying this in two different ways; in the back-end by updating the activation of items in memory and on the front-en by giving continuous instead of binary feedback for answers.

- Sub idea 1: Show the correctness of the word using colours -> (Green = correct letter correct place, Yellow = correct letter wrong place, Red = wrong letter) -> Variable 1

- Sub idea 2: Update the activation function using by incorporating the normalized Levenshtein Distance. -> Variable 2

## Experiment design

Group 1: Default slim stampen

Group 2: Slim stampen with activation reinforcement based on distance to correct answer

Group 3: Default slim stampen with Coloured letters for correctness

Group 4: Slim stampen with modified activation + coloured letters

## To-do:

- Distance to right answer -> 0-1 -> Levenshtein Distance (https://stackoverflow.com/questions/45783385/normalizing-the-edit-distance) -> Leo
- Base the positive reinforcement of the activation on the distance -> Levenshtein Distance & convert it to range(0,1) -> Leo
- Design user interface with colours for correct/incorrect letters -> Battu
- Design an experiment in opensesame and save data in useful format -> Luca 
- Define measurements & expectations of experiment -> Jelle

## Sources:
* Why Colour coded feedback is good: https://arrow.tudublin.ie/ijap/vol9/iss1/2/
* Pass/fail grading leads to self-regulated learning: https://link.springer.com/article/10.1007/s10459-009-9211-1
* Influence of Pass/Fail and Discretionary Grading on Learning: https://sherrimelrosepublications.pressbooks.com/chapter/pass-fail-and-discretionary-grading-a-snapshot-of-their-influences-on-learning/
* Performance based feedback increases dopamine output: https://www.emerald.com/insight/content/doi/10.1108/S0749-742320160000019015/full/html
* General feedback improves learning: https://psycnet.apa.org/doiLanding?doi=10.1037%2F0278-7393.31.1.3

source: https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1469-8986.1974.tb01127.x 
source: https://psycnet.apa.org/doiLanding?doi=10.1037%2F0278-7393.31.1.3