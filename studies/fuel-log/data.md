# Fuel log: columns

| Column | Meaning | Unit |
|---|---|---|
| date | Day of the fill-up | YYYY-MM-DD |
| odometer_km | Odometer reading at the pump, before filling | km |
| litres | Fuel put in, from the pump display | litres |
| ksh | Amount paid | KSh |
| full_tank | `yes` if filled to the first click-off, otherwise `no` | yes/no |
| station | Station name and town | text |

km per litre is only calculated between two consecutive full-tank fill-ups:
the distance between them divided by the litres of the second.
