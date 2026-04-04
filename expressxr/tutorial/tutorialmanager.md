# TutorialManager

Class in [ExPresSXR.Tutorial](./expressxr.tutorial.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Manages the process of a tutorial handling the individual.


```csharp
public class TutorialManager : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnTutorialCompleted](./expressxr.tutorial.tutorialmanager.ontutorialcompleted.md)|Emitted when the tutorial ended.|
|[OnTutorialStarted](./expressxr.tutorial.tutorialmanager.ontutorialstarted.md)|Emitted when the tutorial is started.|
|[OnTutorialStepCompleted](./expressxr.tutorial.tutorialmanager.ontutorialstepcompleted.md)|Completion event invoked when a tutorial step is completed.|
|[OnTutorialStepStarted](./expressxr.tutorial.tutorialmanager.ontutorialstepstarted.md)|Completion event invoked with the index of the started tutorial step.|

## Methods

|Name|Description|
|:---|:---|
|[CompleteTutorial()](./expressxr.tutorial.tutorialmanager.completetutorial.md)|(Force) completes the tutorial.|
|[IncreaseStep()](./expressxr.tutorial.tutorialmanager.increasestep.md)|Increases the current tutorial step.|
|[IncreaseStepFrom(int)](./expressxr.tutorial.tutorialmanager.increasestepfrom.md)|Increases the current tutorial step if the current step is equal to the provided idx.|
|[StartTutorial()](./expressxr.tutorial.tutorialmanager.starttutorial.md)|Starts the tutorial.|

## Properties

|Name|Description|
|:---|:---|
|[CurrentStep](./expressxr.tutorial.tutorialmanager.currentstep.md)|Readonly field of the current step in the tutorial.|
|[NumSteps](./expressxr.tutorial.tutorialmanager.numsteps.md)|Number of steps in the tutorial.|

