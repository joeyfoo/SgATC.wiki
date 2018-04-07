Current tentative beacon assignments

| Beacon Type | Function | Data |
| --- | --- | --- |
| 31 | Target and safety speeds, effective immediately | `tttsss`, where ttt is 3-digit target speed, sss is 3-digit safety speed
| 32 | Upcoming target and safety speeds | `dddtttsss`, where ddd is distance to the start of the new speed limits, and ttt and sss is the same as above.
| 33 | Distance to stop point | `distance` in meters. Position at regular intervals (I use 500, 25, and 2 away from stop point) |
