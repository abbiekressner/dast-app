# Danish Sentence Test (DAST) #

The Danish Sentence Test (DAST) app is an application for facilitating
speech-in-noise testing with material from the DAST and ECO-DAST corpora of audio 
and audio-visual recordings.


## Download ##

* **Version 4.1.1 (recommended):** [Download the zip file](https://github.com/abbiekressner/dast-app/archive/refs/tags/4.1.1.zip). Use this version unless you are helping to test 4.2. If you use ECO-DAST, note that this version scores the words marked as "ignored" in the corpus as ordinary words. This is fixed in version 4.2.

* **Version 4.2 beta 1 (December 2026, for testing only):** [Download the zip file](https://github.com/abbiekressner/dast-app/archive/refs/tags/4.2-beta1.zip) or [see what is new](https://github.com/abbiekressner/dast-app/releases/tag/4.2-beta1). This version has not yet been tested in the lab.


## Installation ##

1. Download the version you need (see above) and unzip it. Git users can also clone or fork this repository.

2. Download the desired corpus or corpora:
  * Danish Sentence Test (DAST) Sentences corpus (https://doi.org/10.11583/DTU.24058110)
  * Everyday Conversational Danish Sentence Test (ECO-DAST) corpus (https://doi.org/10.11583/DTU.30001423)

3. Move the speech material into your `dast-app` folder as follows:  
  `../dast-app/DAST.mlapp`
  `../dast-app/DASTchannels.mlapp`  
  `../dast-app/DASTsettings.mlapp`
  `../dast-app/files/`
  `../dast-app/presets/`
  `../dast-app/Corpus_DAST/`
  `../dast-app/Corpus_ECODAST/`

Note that you should maintain the file structure within each corpus folder(s). Specifically, there should be three subfolders (i.e., 'metadata','speech','noise'). For example:
  `../dast-app/Corpus_DAST/metadata/`
  `../dast-app/Corpus_DAST/speech/`
  `../dast-app/Corpus_DAST/noise/`


## Usage ##

### With a Matlab license ###
* Open Matlab (NOTE requires 2022a or later)
* Change your current directory to the DAST-app repository
* Start the application by running DAST.mlapp

### Without a Matlab license ###
* Compiled, standalone versions are in development. Stay tuned...


## Known issues ##

* Audio-visual presentation does not currently work. The aim is to get it working again in a future version, but there is no date yet. See the issue list on GitHub (https://github.com/abbiekressner/dast-app/issues) for details. Audio-only presentation is not affected.


## Webinar ##

* "Danish Sentence Test", Danish Sound Cluster, 9 April 2026. With Abigail Anne Kressner, Pernilla Kjær Andersen, Anja Kofoed Pedersen, Lars Bramsløw and Brian Kai Loong Man. Recording: https://www.youtube.com/watch?v=5e0fYdZ7vjE


## Publications ##

If you use the app, please cite the publication(s) for the material you use.

### DAST ###

* Kressner, A. A., Rico, K. M. J., Kizach, J., Man, B. K. L., Pedersen, A. K., Bramsløw, L., Hansen, L. B., Balling, L. W., Kirkwood, B., May, T., "A corpus of audio-visual recordings of linguistically balanced, Danish sentences for speech-in-noise experiments". In: Speech Communication 165 (2024), 103141. doi: https://doi.org/10.1016/j.specom.2024.103141

* Kressner, A. A., Jensen-Rico, K. M., Kofoed Pedersen, A., Bramsløw, L., Kirkwood, B., "Psychoacoustic characterisation of linguistically balanced, Danish sentences for speech-in-noise experiments". In: International Journal of Audiology 64.11 (2025), 1129–1137. doi: https://doi.org/10.1080/14992027.2025.2470378. Correction (2026): https://doi.org/10.1080/14992027.2026.2768718

* Kressner, A. A., Jensen-Rico, K. M., Kofoed Pedersen, A., Bramsløw, L., Kirkwood, B., "Validation of the Adaptive Danish Sentence Test (DAST): Normative Data from a Template-Based, Linguistically Rich Sentence-in-Noise Test". In: Audiology Research 16.3 (2026), 75. doi: https://doi.org/10.3390/audiolres16030075

* Man, B. K. L., Andersen, T. S., Kressner, A. A., "Audiovisual psychometric characterization and list optimization of linguistically rich Danish sentences in noise". In: International Journal of Audiology (in review).

### ECO-DAST ###

* Andersen, P. K., Bramsløw, L., Pedersen, A. K., Dau, T., Kressner, A. A., "Using more realistic speech material to enhance ecological validity in the Everyday Conversational Danish Sentence Test". In: The Journal of the Acoustical Society of America 159.4 (2026), 3062–3074. doi: https://doi.org/10.1121/10.0043241

### Quick-DAST ###

* Kressner, A. A., Jensen-Rico, K. M., Jordell, D. H., Kjærbøl, E., "The Quick Danish Sentence Test (Quick-DAST) for measuring speech reception thresholds clinically" (in preparation).


## License ##

The app may be used and modified for your own purposes. It will be released under an open source license, and a LICENSE file will be added once the choice of license has been formally confirmed.

The DAST and ECO-DAST corpora are licensed separately under Attribution-NonCommercial-NoDerivatives 4.0 International (http://creativecommons.org/licenses/by-nc-nd/4.0/).


## Contact ##
* Abigail Anne Kressner (aakress@dtu.dk)