# Speckl

## Speckl is still under active development and things may change or evolve quickly without immediate updates to the documentation! We still have plans to continue training each detection model beyond the 2–6 hour mark to improve detection accuracy and expand coverage of audio formats and processing techniques. As models begin to stabilize and/or wrap up, we'll be including their optimizer steps, training schedules, and performance benchmarks in the documentation to provide users with a clearer understanding of each model's capabilities and limitations.

### We are still actively working on CPU-ready implementations of our detection models to ensure broader accessibility and usability across different hardware configurations as well as desktop applications for the less technically inclined or those without access to high-performance computing resources.

### Once training is completed, we have plans to distill all detection models into a single, unified model that retains the capabilities of the individual models while improving efficiency and reducing computational requirements.

### Speckl is a collection of classification models and analytical tools designed for audio format estimation and signal analysis. It provides tools for identifying the characteristics, properties, and processing history of audio signals, enabling independent assessment and classification of audio data.

### Speckl currently supports the detection of a variety of codecs, upscaling methods, upsampled and filled bit depths*, and other audio processing techniques. These capabilities allow users to identify and classify a wide range of audio formats and transformations. At this time, Speckl does not support general-purpose detection of AI-generated or synthetically generated audio.

### So, what is Speckl for?

Alexander Kojevnikov released Spek as a tool for visualizing the spectral content of audio files on 10 May 2010. This creation brought forth a major convenience breakthrough for audio analysis, allowing users to quickly inspect the frequency components and overall structure of audio signals. However, even back then, Spek primarily served as a product for professionals who'd already understood the intricacies of audio processing and spectral analysis. Its utility for casual users or those without specialized knowledge was limited, leaving a gap for more accessible yet powerful audio analysis tools.

Speckl is here to build upon what Alexander initiated with Spek. Our app will have a very similar focus on audio analysis, but with enhanced accessibility, broader detection capabilities, and a user-friendly interface that caters to both casual users and professionals. By combining the foundational principles of spectral visualization with advanced classification models and analytical tools, Speckl aims to make high-quality audio analysis more approachable and actionable for a wider audience.

## Accessibility and interpretation

In order to understand the unfamiliar, one must first have a foundation from which to interpret it. This presents an interesting challenge: how much meaningful information would the average consumer derive from a finding such as "Opus encoded at 128 kbps with CBR"? Without a foundational understanding of audio encoding principles, the information Speckl aims to reveal may remain just as opaque as it was before analysis.

To address this, Speckl provides simplified ternary indicators alongside its more comprehensive analytical findings.

We aim to make advanced audio analysis accessible without compromising the availability of detailed technical information. Users can choose between simplified indicators for quick assessments and comprehensive analytical metrics for more nuanced examination of an audio signal's characteristics and processing history.

Simplified indicators are intentionally coarser representations of the underlying analytical findings. In reducing complex, probabilistic information to readily interpretable classifications, some granularity and contextual information are necessarily lost. Consequently, these indicators may not fully reflect the uncertainties or nuanced relationships present within the underlying detection outputs.

Speckl provides three possible indicator states:

- **Detected:** The available analytical evidence supports the presence of the specified audio characteristic or processing technique.
- **Not detected:** The available analytical evidence does not sufficiently support the presence of the specified characteristic or processing technique.
- **Inconclusive:** The available analytical evidence is insufficient or ambiguous, preventing a sufficiently reliable determination in either direction.

This approach allows users to benefit from Speckl's analytical capabilities without requiring specialist knowledge of audio encoding, digital signal processing, or statistical classification.

Simplified indicators are intended to facilitate interpretation rather than replace detailed analytical findings. Users requiring greater precision, context, or control over classification decisions may access the underlying metrics and adjust the applicable decision thresholds according to their requirements.

Speckl is designed for consumers and professionals alike, providing an accessible yet powerful toolkit for analysing and classifying audio with high accuracy and reliability. Speckl can be used to pre-sort training datasets, assess the integrity of audio collections, or examine the characteristics and processing history of audio files before further use.

Speckl can also assist in organising personal audio collections, though we recommend independently verifying detection results before making consequential or irreversible decisions. Classification errors may occur in either direction, with genuinely lossless audio occasionally being classified as lossy and previously processed audio occasionally going undetected. The frequency and distribution of these errors vary by detection model, audio characteristics, and decision threshold. Users may adjust the decision threshold to balance sensitivity and specificity according to their individual requirements and tolerance for misclassification.

## Limitations

Speckl's analysis is limited to frequencies at or below 22.05 kHz, regardless of the input audio's native sampling rate. Consequently, processing artefacts occurring exclusively above this frequency may remain undetected.

Although many characteristic artefacts associated with conventional lossy codecs occur within Speckl's observable frequency range, certain high-resolution audio transformations, including upscaling, bandwidth extension, and ultrasonic spectral manipulation, may not be reliably identified.

The absence of detected processing artefacts should not be interpreted as definitive confirmation of an audio file's native resolution, lossless provenance, or unaltered processing history. Audio signals with different processing histories may exhibit statistically indistinguishable characteristics, particularly following extensive post-processing.

Speckl's detection capabilities are limited to the formats, encoder implementations, and processing techniques supported by its respective models. Unsupported or previously unseen implementations may produce inconclusive or erroneous classifications, particularly where their characteristics closely resemble those of supported implementations.

\* Speckl can detect upsampled bit depths containing zero-padded samples or exhibiting altered noise floor characteristics.

## Supported detections

### Supported codecs and encoders

| Codec | Encoders |
|---|---|
| MP3 | LAME, Fraunhofer mp3enc, Microsoft Media Foundation, Helix, Shine, GOGO, BladeEnc, ISO dist10 |
| MP2 | TwoLAME, tooLAME, FFmpeg |
| AAC-LC | Apple, Fraunhofer FDK, Nero, FFmpeg, Microsoft Media Foundation, FAAC, VisualOn |
| HE-AAC | Apple, Fraunhofer FDK, Nero, 3GPP reference |
| HE-AAC v2 | Fraunhofer FDK, Nero, 3GPP reference |
| xHE-AAC (with and without eSBR) | exhale |
| Opus | libopus, FFmpeg |
| Vorbis | libvorbis, aoTuV |
| Musepack | mppenc (SV7), mpcenc (SV8) |
| WMA | Microsoft WMA v1, v2 and Pro; FFmpeg WMA v1 and v2 |
| AC-3 | FFmpeg |
| E-AC-3 | ICL Forge |
| AC-4 (with and without A-SPX) | ICL Forge |
| DTS | FFmpeg |
| ATRAC1 | atracdenc |
| ATRAC3 | Sony, atracdenc |
| ATRAC3plus | Sony |
| ATRAC9 | Sony |
| SBC | FFmpeg |
| aptX, aptX HD | FFmpeg |
| LDAC | AOSP libldac |
| LHDC | LHDC v5 |
| LC3 | liblc3 |
| SSC | Samsung |
| G.711 | A-law, mu-law |
| G.722, G.723.1, G.726 | FFmpeg |
| G.722.1 | Polycom reference |
| G.729 | bcg729 |
| AMR-NB | opencore-amr |
| AMR-WB | VisualOn amrwbenc |
| EVS | 3GPP reference |
| SILK | Skype SILK SDK |
| Speex | libspeex |
| iLBC | libilbc |
| GSM | libgsm |
| Codec2 | libcodec2 |
| Nellymoser | FFmpeg |
| ADPCM | IMA, Microsoft, Yamaha, SWF (FFmpeg) |
| lossyWAV | lossyWAV 1.4.2 |
| Lossy WavPack | WavPack hybrid mode |
| MQA | MQA encoder (undecoded carrier and decoded output) |

Codec findings include estimates of the bitrate mode (CBR, ABR or VBR), average bitrate, and likely encoder implementation. These findings are inferred from characteristics of the decoded audio signal rather than retrieved from codec-specific metadata or container information.

### Upscaling and bandwidth extension

| Method | Variants |
|---|---|
| Dango | Reconstructed outputs |
| HiFi-GAN BWE (Brentspell) | Public checkpoints and derived builds |
| Apollo | Original, Lew vocal v2, Lew universal |
| AudioSR | Basic, speech |
| FlashSR | v1, v2 inference configuration |
| UniverSR | Audio, speech |
| FlowHigh | Basic, independent adaptive, ONNX |
| HRAudioWizard | HFP V1, V2, V3 |
| Mirror imaging | Upsampling without adequate anti-imaging filtering |

### Bit depth

| Detection | Notes |
|---|---|
| Upsampled bit depth | Lower-bit-depth audio padded into a higher-bit-depth container |
| Filled bit depth | Previously padded low-order bits subsequently populated through dither, gain adjustment, resampling, or other processing |
| Effective bit depth | Estimated effective signal resolution relative to the container bit depth |
| lossyWAV block zeroing | Deterministic sample-level check |

### Processing and conversion

| Detection | Notes |
|---|---|
| Lowpass filtering | Cutoff frequency, slope and phase characteristics |
| Resampling | Sampling rate and implementation |
| Dither | Type and associated bit depth |
| Dynamics | Limiting, clipping and saturation |
| Exciters | Artificial harmonic enhancement |
| Format conversion | DSD to PCM, DXD downsampling |
| Cross-chain transcoding | Successive lossy encoding stages |
| Mono derivation | Exact dual mono, mono fold-down |
| G.711 companding | Deterministic check against mu-law and A-law sample grids |
| Sample-based synthesis | SoundFont rendering |

## Detection performance

For the codec detection models listed above, the mean verdict AUC is 0.980.

For the upscaling and bandwidth extension detection models listed above, the mean verdict AUC is 0.981.

Verdict AUC refers to the area under the receiver operating characteristic (ROC) curve for each model's binary classification verdict. It is measured using held-out audio clips of 5.9 seconds in duration, sourced from recordings excluded from training. Evaluation compares audio processed using the model's target codec or upscaling method against lossless control audio subjected to common processing techniques, including filtering, dithering, resampling, and mastering.

The AUC represents the probability that a randomly selected positive example receives a higher detection score than a randomly selected negative example, with ties receiving half credit. An AUC of 1.0 represents perfect discrimination, while an AUC of 0.5 represents chance-level discrimination. This metric is independent of any fixed decision threshold and is calculated individually for each model before being averaged across the respective detection category.

At a fixed decision threshold of 0.5, the following mean classification rates were observed:

| Metric | Codecs | Upscaling and bandwidth extension |
|---|---|---|
| True positive rate (sensitivity) | 0.944 | 0.921 |
| True negative rate (specificity) | 0.918 | 0.953 |
| False positive rate | 0.082 | 0.047 |
| False negative rate | 0.056 | 0.079 |
| Balanced accuracy | 0.931 | 0.937 |
| Verdict AUC | 0.980 | 0.981 |

These figures represent mean performance across individual detection models and should not be interpreted as the aggregate classification accuracy of Speckl when multiple detectors are employed simultaneously.

Verdict AUC and the associated classification rates describe binary detection performance. They do not independently establish the accuracy of codec attribution, encoder identification, bitrate estimation, bitrate mode classification, or other secondary findings.

## Processing methodology

During processing, input audio is decoded to PCM to provide a consistent numerical representation of the underlying audio signal. This separates the signal from codec-specific tags, metadata, and container-level information, allowing Speckl to analyse the audio content independently of its declared format or encoding history.

This approach enables Speckl to identify residual characteristics associated with previous encoding or processing stages, even when the audio has subsequently been converted to a different format or stored within a lossless container.

For example, audio previously encoded using a lossy codec may retain identifiable compression artefacts after conversion to FLAC or WAV. Speckl analyses these residual characteristics rather than relying on the current container format as an indication of the audio's provenance.

## Model training

Individual codec detection models were trained for a minimum of two hours, with speech-oriented codecs generally requiring shorter training periods and other codecs receiving up to six hours of training per codec.

Each codec detection model was countertrained using audio processed by similar or closely related codecs to improve discrimination between implementations and reduce false positive classifications arising from shared or overlapping signal characteristics.

Our training data consisted of studio-quality masters, studio-quality stems, high-resolution intermediate mixes, post-processed SoundFont-rendered audio, mixed stems containing individual lossy effects, and various combinations thereof. These materials were selected to improve detection performance across a wide range of audio characteristics, production techniques, and processing histories.

Particular emphasis was placed on low-frequency stems during training to capture subtle processing artefacts in bass instruments, kick drums, and other low-frequency elements. Such material may contain limited high-frequency information by design, making it particularly susceptible to misclassification by detection methods that rely heavily on spectral bandwidth or high-frequency characteristics.

SoundFont-rendered audio was introduced during the final stage of training following the identification of potential shortcomings in earlier models' ability to distinguish lossy compression artefacts from inherent spectral limitations associated with sample-based synthesis.

SoundFont libraries frequently contain samples with restricted native sampling rates, limited spectral bandwidth, and other characteristics that may resemble those introduced by lossy encoding. SoundFont rendering is not inherently a lossy encoding process, although the underlying samples may have undergone lossy encoding or other processing prior to their inclusion in a library.

The inclusion of SoundFont-rendered material was therefore important for improving discrimination between genuinely lossy audio and audio exhibiting similar spectral characteristics as a consequence of its source material, synthesis methodology, or production history.

## Disclaimer

Due to the probabilistic nature of neural network-based classification and the inherent limitations of signal-level audio analysis, the following disclaimer applies:

THE NEURAL NETWORK-BASED DETECTION MODELS EMPLOYED BY SPECKL RELY ON LEARNED PATTERNS AND STATISTICAL INFERENCE. WHILE THESE MODELS HAVE DEMONSTRATED HIGH ACCURACY IN IDENTIFYING CODECS, UPSCALING, AND OTHER AUDIO PROCESSING TECHNIQUES, THEIR OUTPUTS ARE PROBABILISTIC IN NATURE AND DO NOT CONSTITUTE CONCLUSIVE OR DEFINITIVE DETERMINATIONS.

CERTAIN ANALYTICAL FUNCTIONS EMPLOYED BY SPECKL UTILISE DETERMINISTIC SIGNAL-LEVEL CHECKS. WHILE SUCH CHECKS MAY ESTABLISH THE PRESENCE OF SPECIFIC NUMERICAL OR STRUCTURAL CHARACTERISTICS WITHIN AN AUDIO SIGNAL, THE PRESENCE OF THESE CHARACTERISTICS DOES NOT NECESSARILY ESTABLISH THEIR ORIGIN, CAUSE, OR COMPLETE PROCESSING HISTORY.

DETECTION RESULTS MAY CONTAIN INACCURACIES, INCLUDING FALSE POSITIVES, FALSE NEGATIVES, AND OTHER MISCLASSIFICATIONS, PARTICULARLY WHEN ANALYSING UNCOMMON, HIGHLY PROCESSED, OR OTHERWISE ATYPICAL AUDIO MATERIAL. THE ABSENCE OF A POSITIVE DETECTION DOES NOT CONSTITUTE A GUARANTEE THAT THE ANALYSED AUDIO HAS NOT UNDERGONE LOSSY ENCODING, UPSCALING, OR OTHER PROCESSING.

USERS ARE ADVISED TO EXERCISE INDEPENDENT JUDGEMENT AND EMPLOY ADDITIONAL VERIFICATION METHODS BEFORE TAKING ACTION BASED ON ANY DETECTION OUTPUT, PARTICULARLY WHERE SUCH ACTION MAY RESULT IN THE PERMANENT LOSS OR MODIFICATION OF AUDIO CONTENT.

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, SPECKL SHALL NOT BE LIABLE FOR ANY LOSS, DAMAGE, DELETION, ALTERATION, CORRUPTION, OR OTHER MODIFICATION OF AUDIO CONTENT ARISING FROM OR IN CONNECTION WITH A USER'S RELIANCE ON DETECTION OUTPUTS, WHETHER ACCURATE OR OTHERWISE. ANY ACTION TAKEN ON THE BASIS OF SUCH OUTPUTS IS UNDERTAKEN AT THE USER'S OWN DISCRETION AND RISK.

## Legal Acknowledgements and Disclaimers

Speckl's use of the Fraunhofer IIS mp3enc encoder is confined to internal research, computational analysis, characterisation of encoding artefacts, and model development. Such activities do not involve the redistribution of the encoder, its proprietary implementation, or the underlying encoded training corpus.

The copy of mp3enc utilised in the development of Speckl is a legitimately acquired, fully activated commercial release, distinct from the demonstration version and not activated through unauthorised third-party registration codes.

Accordingly, the evaluation-only restrictions expressly applicable to the demonstration version are not presumed to govern the commercial release. The maintainers acknowledge that the original commercial licensing terms are not presently available for independent verification.

Upon receipt of a substantiated request from an authorised representative of Fraunhofer IIS, the maintainers may, at their discretion, discontinue use of mp3enc, remove associated functionality from the codebase, or exclude its outputs from subsequent model development.

Any such voluntary action shall not, in itself, constitute an admission of wrongdoing, liability, infringement, or contractual non-compliance by Speckl or its contributors.

The maintainers expressly reserve all applicable statutory rights to observe, study, test, and analyse the functionality and observable outputs of lawfully acquired software, including those afforded under §§ 69d(3) and 69g(2) of the German Copyright Act (Urheberrechtsgesetz).

These rights may be exercised for the purposes of independent implementation, encoding and decoding research, characterisation of compression-induced artefacts, and continued analytical and model development activities, to the extent permitted by applicable law.

A verbatim copy of the mp3enc demonstration version End-User License Agreement is reproduced below for historical and informational reference. Its inclusion does not constitute an acknowledgement that its provisions govern the commercial release utilised in the development of Speckl.

A verbatim copy of the mp3enc DEMO VERSION license is included below for reference as no known authentic source of the activated version license text is readily available elsewhere:
```text
FRAUNHOFER IIS
ELECTRONIC END USER LICENSE AGREEMENT
FOR MP3ENC COMMAND LINE MP3 TOOLS (DEMOVERSION)

IMPORTANT-READ CAREFULLY:

IF THE COPY OF THE SOFTWARE YOU RECEIVED WAS ACCOMPANIED BY A PRINTED OR OTHER FORM OF "HARD-COPY" END-USER LICENSE AGREEMENT WHOSE TERMS VARY FROM THIS AGREEMENT, THEN THE HARD-COPY END-USER LICENSE AGREEMENT GOVERNS YOUR USE OF THE SOFTWARE.

Any third-party software that is provided with the Software with such third-party's license agreement (in either electronic or printed form) is included for use at your option. If you choose to use such software, then such use shall be governed by such third-party's license and not by this Agreement.

This Fraunhofer IIS End-User License Agreement ("Agreement") is an agreement between you (either an individual or a single entity) and Fraunhofer IIS for the Fraunhofer IIS software product(s) identified above which may include associated media, printed materials, and "online" or electronic documentation ("SOFTWARE"). The term "SOFTWARE" also shall include any upgrades, modified versions or updates of the SOFTWARE licensed to you by Fraunhofer IIS. By installing, copying, or otherwise using the SOFTWARE, you agree to be bound by the terms of this Agreement. If you do not agree to the terms of this Agreement, do not install or use the SOFTWARE.

The SOFTWARE is protected by copyright laws and international copyright treaties, as well as other intellectual property laws and treaties. The SOFTWARE is licensed, not sold.

Upon your acceptance of this Agreement, Fraunhofer IIS grants to you a nonexclusive license to use the SOFTWARE, provided that you agree to the following:

I. GRANT OF LICENSE.

(1) Installation and Use.
You may install and use the SOFTWARE free of charge, provided however, such use being solely for purposes of testing and evaluating the SOFTWARE. You must acquire a commercial release of the SOFTWARE in order to use it for any other purpose.

(2) Limitations.
The license and right for the use of this SOFTWARE does not include the right to create, generate, encode or otherwise modify data or bit streams:

(a) to be used, sold, published, distributed, disposed of or otherwise marketed via pre-recorded media, such as but not limited to CD-ROM, magnetic tapes, memory cards and the like;

(b) to be used, sold, reproduced, published, distributed, disposed of or otherwise marketed via any kind of network, if a user will have to pay a monetary or equivalent compensation for the access, copying etc. of such data or bit stream;

(c) for the purpose of broadcast and/or radio and/or multicast service transmission such as but not limited to "Internet Radio" and the like.

(3) Backup Copies.
You may also make one copy of the SOFTWARE itself for backup purposes, provided that all proprietary notices are reproduced on such backup copy.

II. DESCRIPTION OF OTHER RIGHTS AND LIMITATIONS.

(1) Maintenance of Copyright Notices.
You are not entitled to remove or alter any copyright notices on all copies of the SOFTWARE.

(2) Distribution.
You may not distribute copies of the SOFTWARE to third parties.

(3) Rental.
You may not rent, lease or lend the SOFTWARE.

(4) Public Evaluation
You may not use the SOFTWARE for means of public evaluation or written commentary without prior written consent of Fraunhofer IIS.

III. TERMINATION.

The term of this Agreement will be 30 (thirty) years. Without prejudice to any other rights, Fraunhofer IIS may terminate this Agreement if you fail to comply with the terms and conditions of this Agreement. In such events, you must destroy all copies of the SOFTWARE.

IV. COPYRIGHT.

All title, including but not limited to copyrights, in and to the SOFTWARE and any copies thereof are owned by Fraunhofer IIS and/or its suppliers. All title and intellectual property rights in and to the content which may be accessed through use of the SOFTWARE is the property of the respective content owner and may be protected by applicable copyright or other intellectual property laws and treaties. This Agreement grants you no rights to use such content. All rights not expressly granted are reserved by Fraunhofer IIS.

V. WARRANTY.

(1) Fraunhofer IIS guarantees the use of generally accepted rules of technology as well as scientific care, but not actual attainment of the research and development goal.

(2) Fraunhofer IIS is entitled to remedy defects that may occur. Should such remedy be to no avail, the client has the option of either demanding a reduction in the fee or the cancellation of the Agreement. Further rights of warranty are precluded hereby.

(3) Warranty is limited to six months from the date of delivery of the SOFTWARE. This also applies to warranty claims that are not subject to the statutory warranty periods.

VI. LIABILITY.

The liability of Fraunhofer IIS and its legal representatives and those employed in fulfillment of the contract, arising from breaches of contract or tort is limited to cases of intent, gross negligence, lack of warranted quality (characteristics) and violation of a responsibility, which would jeopardize the contractual objectives.

VII. GOVERNING LAW.

This Agreement is governed by the laws of Germany.