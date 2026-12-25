# Sign of life

A small helper for testing my own program. While the program works on my laptop, it orders one run of [this workflow](.github/workflows/alive.yml) every ten minutes. Each new run cancels the one before it, so cancelled runs are normal here.

If no new run comes for 20 minutes, the last one fails, and GitHub sends me an e-mail. Then I know that the program or the laptop has stopped.

Nothing else is here: no code of the program, no results, no data.
