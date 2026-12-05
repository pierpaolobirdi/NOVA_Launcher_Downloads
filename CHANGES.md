- Run as administrator: the launcher did not notice that DCS closed (no "DCS closed", the apps not closed with it) when DCS, started through
  the Windows shell, took more than 2 s to be seen: the session counted from when it was found, so that DCS looked older than the launch
  and was not taken as its own. It now counts from when DCS was asked to start (through the shell and through DCS Control).
