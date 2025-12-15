Dispatch Decision Engine (C++)

Overview

This program is a text-based dispatch decision game written in C++ where it follows a visual-novel style along with the player, Robert, making choices during several scenes. With the basic concepts such as functions, booleans, integers, strings, and if/else statements, each choice affects the story and the ending depending on the total score you got. 

The game is divided into five scenes and one epilogue. Each represents each decision and the epilogue summarizes the results of all choices.

Structure of the Program

Void functions are used for each scene and variables are used to store the game so that decisions made in earlier scenes can affect later ones. No advanced features such as classes, loops, arrays, or pointers are used.

Variables

isMerciful

This boolean tracks if Robert chose to show mercy during the scene of interrogation. This will affect the ending by deciding combat scenes.

Blazer_Impression_Score

This integer represents how Blonde Blazer views Robert based on his actions, especially during the bar scene.

isRomanticTensionActive

This boolean function shows if a romantic path with Blonde Blazer will activate.


totalScore
This integer will track Robert’s overall score throughout the game.

streetFightFailed

This records whether Robert failed the street fight due to a poor choice.

Function and Decision Path Explanation

scene_interrogation()

This scene is where Robert interrogates a criminal who is in danger. If the player chooses to save him, Robert will be marked as merciful. If the player lets him fall, Robert will become more ruthless. This is being described later in the game where the decision will affect how Robert behaves.

scene_street_fight()

This scene chooses which hand Robert will use to attack an enemy. Choosing the right hand will lead to a failure and trigger the streetFightFailed variable. Choosing the left hand won’t trigger the variable and will succeed and increase Robert’s score.

scene_bar_flambae()

This scene handles consequences where Robert reacts to Flambae, causing trouble in a superhero bar. Throwing water will cause a calmer outcome and a small increase in Blonde Blazer’s impression, but throwing alcohol will create chaos and will greatly increase her impression score.

scene_billboard()

This scene is a romantic arc where Robert shares a moment with Blonde Blazer on a billboard. Choosing him to kiss her will activate the romantic route, while letting the moment pass keeps the tension unresolved.
scene_combat_toxic()

This final decision states whether Robert must choose either a flashy move and a brutal attack. The result and narration will depend on both the chosen move and if Robert is merciful. This scene will demonstrate how earlier decisions can affect later outcomes using simple conditional logic.

epilogue_summary()

This  epilogue summarizes all decisions where Robert's reputation will depend on a score based on his decisions that he made. Additionally, those decisions were Blonde Blazer’s impression of him, a romance was formed, and how well Robert performed overall. The ending will change based on the values of the variables.

Program Flow

For every scene, the main function will run in exact order. Each will update variables based on the player's choices. After all scenes have been completed, the epilogue function will read those variables and print the final outcome.
