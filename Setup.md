The learning environment consists of two parts, the Unity project in which the learning environment is created and run, and the gamification engine running in the background supporting the gamification features. In order to play the game, the gamification engine is required to run in the background.

## Requirements

* Docker
* Python3
* Unity 2021.3.0f1 (newer versions might work but are not tested)
* VR Device (tested with Meta Quest 2 via Oculus Link; other devices should be easy to add due to OpenXR being used)

## Unity Project Setup

1. Clone the repository and open the folder `GaMoVR` with Unity.
2. If you are using a VR device other than a Meta/Oculus device, make sure to add the Interaction Profiles under `Project Settings -> XR Plugin Management -> OpenXR -> Interaction Profiles`

## Gamification Engine Setup

1. Start the Gamification Engine following the instructions in their [Wiki](https://github.com/smartcommunitylab/smartcampus.gamification/wiki/Setup/c31e3538769361024027ee5a67af2a690a0cda89). 

Note: this is an old version that was last used during the development of GaMoVR. The instructions have not been updated and tested with newer versions of the gamification engine! 

The version used during development of GaMoVR can be found in this [commit](https://github.com/smartcommunitylab/smartcampus.gamification/tree/3b98430cc0d4e12d454c264412ab25a247356163).

In addition to the steps listed there, add the following line to the `gamification.env` file:
```
SPRING_DATA_MONGODB_URL=mongodb://gamification-mongo:27017/gamification
```

2. Run the configuration script found under `./Gamification-Engine-Settings/config.py` with the base URL of the gamification engine as parameter. E.g. if the engine is running on `localhost` with the default port, run the script with the following command.

```
python3 ./Gamification-Engine-Settings/config.py localhost:8010
```

The script will prompt you to enter the username and password you entered during the gamification engine setup in Step 1.

3. In the Unity project open the file `Assets/ConfigurationFiles/GamificationEngineConfiguration.asset` in the Inspector. Enter the base URL (the same passed to the configuration script), username, password, and GameId (if changed from the default value in the configuration script run in Step 2).