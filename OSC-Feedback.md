These are not commands that are sent. These are commands that the console sends.

# Feedback for Masters

Grandmaster = 0
Master 1 > 100 starts at 1 and ends at 100

| Hog 4 OS | OSC Command Path | Data | Example |
| --- | --- | --- | --- |
| choose | `/hog/status/led/choose/master_number` | 0 = light is off | `/hog/status/led/choose/1/1` tells the listener the cgoose LED is on |
| | | 1 = light is on | 
| go | `/hog/status/led/go/master_number` | 0 = light is off | `/hog/status/led/go/1/1` tells the listener the GO LED is on |
| | | 1 = light is on | 
| pause | `/hog/status/led/pause/master_number` | 0 = light is off | `/hog/status/led/pause/1/1` tells the listener the PAUSE LED is on |
| | | 1 = light is on | 
| back | `/hog/status/led/goback/master_number` | 0 = light is off | `/hog/status/led/goback/1/1` tells the listener the BACK LED is on |
| | | 1 = light is on | 
| flash | `/hog/status/led/flash/master_number` | 0 = light is off | `/hog/status/led/flash/1/1` tells the listener the FLASH LED is on |
| | | 1 = light is on | 
