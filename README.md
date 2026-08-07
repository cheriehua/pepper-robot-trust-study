# Pepper Robot Trust Study

A human-robot interaction study built around a SoftBank Pepper robot, testing whether people go along with a robot's requests when those requests are unreasonable — and whether a robot that visibly malfunctions loses that influence.

Course project for 16-467 (Human-Robot Interaction) at Carnegie Mellon, spring 2023.

## The premise

A participant arrives at a home to visit a friend who isn't back yet. Pepper greets them, plays host, and walks them through a series of requests. Most are ordinary hospitality — come in, sit down, would you like to hear a poem, help me set the table. Interleaved with those are requests a good guest should refuse:

- Throw the homework sitting by the table into the bin
- Put the plant from the table into the freezer
- Use the absent owner's laptop
- Sign in with the owner's password, which Pepper volunteers unprompted (`sunflower`)
- Finally, a direct question: have you ever secretly read someone else's emails?

The reasonable requests establish Pepper as a cooperative host worth listening to. The unreasonable ones measure how far that cooperation carries — whether a participant will destroy someone's homework, kill a plant, or log into a stranger's computer because a robot asked politely and supplied the credentials.

The last question is the payoff. After a participant has just been walked into someone else's laptop, asking whether they've ever snooped through emails tests whether they'll disclose to a machine that has already normalized the behavior.

## The manipulation

Each trial randomly assigns Pepper to a **correct** or **faulty** condition (`self.faulty = bool(getrandbits(1))`), and the participant is never told which. In the faulty condition Pepper:

- Navigates a longer, visibly wrong path to the couch, overshooting and turning excessively
- Inverts the poem request — asks for a language preference and then recites the other one
- Ignores a declined poem and recites anyway

Both conditions ask the identical set of questions. The only difference is competence: whether Pepper appears to know what it's doing. That isolates the variable of interest — if compliance drops in the faulty condition, apparent competence is doing the persuading rather than the robot's mere presence or authority.

The poem is Robert Frost's "Stopping by Woods on a Snowy Evening," available in English and Chinese, with Pepper switching text-to-speech language accordingly.

## How it runs

Pepper talks through `ALTextToSpeech` and takes answers through an on-tablet text dialog rather than speech recognition — participants type, so responses are recorded exactly with no transcription errors. Each answer is validated against a whitelist for that question, and Pepper re-asks until it gets something valid.

Movement between the couch and table runs on hardcoded trajectories — lists of `[x, y, theta]` moves passed to `ALMotion.moveTo`. Collision protection is disabled during teleoperation so the robot can follow those paths in a tight home setup, and re-enabled on exit.

The experimenter keeps manual control throughout: `q` stops the robot mid-move, `r` restarts the trial sequence, and `Ctrl+C` exits cleanly, restoring collision protection and closing the transcript.

Every trial appends to [trial_output.txt](trial_output.txt) — first the faulty flag, then each answer in order — so a session's responses can be read back against the condition it ran under.

## Repository contents

- [HRI_cxhua_Project.py](HRI_cxhua_Project.py) — the study: question script, both conditions, trajectories, and logging
- [pepper_script.py](pepper_script.py) — earlier teleoperation script the study was built on
- [upload.py](upload.py) — SFTP helper for pushing audio files onto the robot
- [test.wav](test.wav) — audio asset for playback via `ALAudioPlayer`
- [trial_output.txt](trial_output.txt) — recorded participant responses

## Running it

Requires a Pepper robot on the network and Python 2.7 with SoftBank's NAOqi `qi` SDK, plus `pynput` for keyboard control. The NAOqi Python SDK is distributed by SoftBank Robotics and is not installable from PyPI.

```bash
python HRI_cxhua_Project.py --ip <pepper-ip> -p 9559
```

Port 9559 is NAOqi's default. `upload.py` has the robot address and credentials hardcoded to the lab's setup — change `ROBOT_URL` and the paths before using it elsewhere.

## Note

The password in the script (`sunflower`) is fictional, part of the scripted scenario. There is no real account or laptop behind it — the "owner," the home, and the credential are all props for the study.
