**set_reschedule_range_start** and **set_reschedule_range_end** sets the start/end of a range. Reschedules are only authorized within this range. By default, there is no range.

| Command                                                 | Examples                                      |
| ------------------------------------------------------- | --------------------------------------------- |
| `::set_reschedule_range_begin <day_name> <time: HH:mm>` | `::set_reschedule_range_begin Thursday 12:00` |
|                                                         | `::set_reschedule_range_begin` (reset range)  |

**IMPORTANT**: You must have admin rights on the bot to use this command.