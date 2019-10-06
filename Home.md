# Quick Start Guide

Core Time Manager is a custom Time Manager which behaves similarly to the Time class. Note: this class depends on Core Update Manager, so you need to install that as well (https://github.com/Kolyasisan/Core-Update-Manager).

Here are all the variables that you can get:
* optimalDeltaTime - get deltaTime for this frame, but filtered and accounted for potential Heartbeat Stutter
* optimalUnscaledDeltaTime - same as optimalDeltaTime, but unaffected by the timeScale
* trueDeltaTime - same as Time.deltaTime
* trueUnscaledDeltaTime - same as Time.unscaledDeltaTime
* timeScale - scales the time for all the scaled CoreTime values
* perfectDeltaTime - an imaginary perfect frame time according to your current settings. Accounts for your refresh rate and vSync count. (Note: due to a new behaviour introduced in 2019.3, this can give wrong results if your gamewindow is configured with VSync forced off)
* time - same as Time.time.
* gameTime - same as Time.time, but for the GameplayLoop of the CoreUpdateManager (e.g. does not update when the loop is on pause).
* timeSinceLastBreak - the time since the last break. A break is an event that resets the time to zero and is performed via the ResetTimeValues() method. It also flows back to zero automatically if it reaches a very high value. Useful for code that depends on a value with behaviour similar to Time.time, but with a certain guaranteed float precision.
* gameTimeSinceLastBreak - same as timeSinceLastBreak, but incremented only in the GameplayLoop of the CoreUpdateManager.