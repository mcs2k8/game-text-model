# game-text-model

One file lives here, as a release download: a small open language model in GGUF form. A game prototype of mine fetches it when it starts.

The model is another party's work, passed on unchanged. Each release's notes name the model, the page it came from and its licence. The text of the Apache 2.0 licence, which the models used so far are under, is in `LICENSE-APACHE-2.0.txt`.

How the game uses it: it asks GitHub for the latest release of this repository, downloads the first file whose name ends in `.gguf` when it has none or holds an older one, and keeps that file on the phone.
