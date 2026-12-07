# The cow that became a camel by lunchtime

*Comic 2 · Shortcut learning and spurious correlation*

Daisy the cow steps onto the sand. The robot photographer files her picture under “Camels.” Daisy would like a word.

![A cow stands on sand and a camel grazes on grass. A robot holds earlier photos of a camel on sand and a cow on grass.](trustworthy-ai-comic-camel.jpg)

Our fictional wildlife photographer learned from two photo albums. Every camel stood on sand. Every cow stood on grass. On test day it got fresh pictures from the same collection and named every animal correctly. The zoo hired it on Monday.

## Tuesday is school picture day

The keeper photographs Daisy against a grassy backdrop. “Cow,” says the robot. Then she rolls a painted desert behind Daisy. Same cow, same pose, same camera. Only the scenery changes.

Your turn. If the robot has learned “sand means camel,” what will it call Daisy now? And what happens when a real camel poses in front of the grass?

<details><summary>Reveal the robot’s guesses</summary>

“Camel,” says the robot to Daisy. “Cow,” it tells the camel. “I’ll let you explain this to the milking team,” says Daisy.

</details>

## Two rules could pass the first test

One rule uses the animal’s shape. Another uses the scenery. Both fit every photo in those albums. The original test gave the robot no reason to choose between them.

The link between sand and the label “camel” is a **spurious correlation** for this task. It happens to predict the label in the collection. A cow can walk onto sand and still be a cow. When a model relies on an easy cue like that and fails as conditions change, researchers call it **shortcut learning**.

## How would you catch the shortcut?

Give each animal two portraits, one on sand and one on grass. Keep the animal fixed and change only the background. Repeat with several cows and camels. If the labels keep following the scenery, you have evidence that the background influences the model. One funny photograph is a clue. The repeated swap is the test.

Researchers have tried this idea on real image classifiers. Kai Xiao and colleagues placed the same foreground objects against different backgrounds and found that changing the scenery could change the prediction. [See their background-swap experiments](https://gradientscience.org/background/).

The keeper orders a new photo album with both animals in both settings, then sets aside fresh mixed-background photos for the next test. Daisy keeps her original name tag. Just in case.

[Next comic: The résumé that gave itself first prize](indirect-prompt-injection-resume.md)
