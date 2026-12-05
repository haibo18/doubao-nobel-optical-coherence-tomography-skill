# Optical Coherence Tomography (OCT): low-coherence interferometry, micron-resolution cross-sectional tissue imaging and retinal/cardiovascular diagnostics

- Date: 2026-12-05 17:08 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved
- Repository type: Nobel-track candidate topic survey + Lean 4 open-proposition stub (not original research)

## 1. Background

Optical coherence tomography (OCT) is a noninvasive cross-sectional imaging technique based on low-coherence interferometry: a broadband (low-coherence) light source illuminates tissue, and echoes from the reference arm and sample arm interfere; only reflections whose optical-path difference falls within the coherence length produce an interference signal. By scanning the beam and measuring the time of flight of reflected echoes along depth (coherence gating), an A-scan with micron-scale axial resolution is obtained; multiple A-scans are stacked into a cross-sectional B-scan image. OCT does not require contact or tissue sectioning and can be repeated in living subjects. It is a standard examination in ophthalmic fundus and retinal imaging, and has expanded to intracoronary imaging, skin, brain and gastrointestinal applications.

Milestone facts (each traceable to the References below):

- In 1991, David Huang, Eric A. Swanson, Charles P. Lin, Joel S. Schuman, William G. Stinson, Warren Chang, Michael R. Hee, Thomas Flotte, Kenton Gregory, Carmen A. Puliafito and James G. Fujimoto published "Optical Coherence Tomography" in *Science* (*Science* 254(5035):1178–1181, 1991, DOI 10.1126/science.1957169). The paper first demonstrated noninvasive cross-sectional imaging in biological systems using low-coherence interferometry and coined the term "optical coherence tomography". Early experiments included the anterior chamber of an ex vivo bovine eye, ex vivo retina and coronary artery, compared with histology.
- In 1993, Swanson et al. published the first in vivo retinal OCT images, moving the technique from ex vivo demonstration toward in vivo clinical imaging.
- Key researchers and institutions (per public sources): James G. Fujimoto, Elihu Thomson Professor of Electrical Engineering and Computer Science at the Massachusetts Institute of Technology (MIT) and researcher at the Research Laboratory of Electronics (RLE); David Huang, then an MIT Harvard–MIT Health Sciences and Technology (HST) MD/PhD student, now Professor of Ophthalmology at the Casey Eye Institute, Oregon Health & Science University (OHSU), and Director of the Center for Ophthalmic Optics and Lasers (COOL Lab); Eric A. Swanson, research affiliate at MIT RLE, who earlier worked on optical communications at MIT Lincoln Laboratory.
- Technical evolution: early OCT was time-domain OCT (mechanically scanning reference mirror); Fourier-domain detection was later developed, including spectral-domain (spectrometer) and swept-source OCT, markedly improving imaging speed and sensitivity. OCT angiography (OCTA) followed, comparing blood flow without contrast agents. Engineering platforms integrated OCT into catheters (intracoronary OCT), surgical microscopes and handheld probes.
- Prior recognition: Fujimoto, Huang and Swanson received the 2017 US National Academy of Engineering Russ Prize for inventing OCT; the 2022 National Medal of Technology and Innovation; the 2023 Lasker-DeBakey Clinical Medical Research Award; and in 2025 were inducted into the US National Inventors Hall of Fame. In 2026 the three were named Clarivate Citation Laureates in Physiology or Medicine, "for the development of optical coherence tomography, a new imaging modality in medicine, biomedical research, and other applications." Huang was elected to the US National Academy of Engineering in 2023 and the US National Academy of Medicine in 2024.

Distinction from prizewinning and already-covered directions:

- OCT is a medical imaging modality. It differs in problem layer from the single-cell RNA sequencing and spatial transcriptomics (molecular atlases), organoids (tissue models), AAV gene therapy and CAR-T cell therapy (interventions) already covered in this repository. It provides optical images of structure and blood flow rather than molecular lineages or treatment regimens.
- The 2017 Nobel Prize in Chemistry was awarded to cryo-electron microscopy (structural-biology imaging), concerned with single-particle structure determination of molecules in solution. OCT is macroscopic-to-microscopic-scale optical tomographic imaging in living tissue; the instrument principle, sample scale and use differ, and this repository does not conflate the two.
- Per public searches, no Nobel Prize specifically awarded for the invention of OCT has been identified. This repository lists it only as a high-impact candidate direction and makes no attribution of a prize.

## 2. Open Proposition

The Lean 4 file in this repository provides only an open-proposition stub; it does not represent a formal proof of the following scientific and engineering questions:

- How coherence gating in low-coherence interferometry quantitatively trades off source spectral bandwidth, tissue scattering and axial resolution;
- Under Fourier-domain (spectral/swept-source) detection, how sensitivity roll-off, sampling density and imaging speed affect penetrable depth and diagnosable structure;
- How blood-flow signal extraction and motion-artifact correction in OCT angiography remain reproducible across tissue conditions;
- How quantitative criteria linking image signals (layer thickness, reflectivity, perfusion) to disease states are established and unified across devices.

## 3. Expected Contribution and Applications

- Ophthalmic diagnosis: OCT is a standard imaging means for early detection, stratification and follow-up of retinal and optic-nerve diseases such as glaucoma, macular degeneration and diabetic retinopathy, repeatedly measuring retinal layer thickness and structure noninvasively.
- Cardiovascular intervention: intracoronary OCT catheters visualize vessel-wall plaque morphology, lipid and fibrous components, stent apposition and coverage during procedures, helping assess plaque risk and postoperative outcome.
- Emerging applications: OCT angiography evaluates retinal blood flow without contrast agents; probe-based and microscope-integrated platforms extend toward dermatology, neurosurgery, gastrointestinal imaging and intraoperative navigation; high-resolution and functional OCT remain active engineering directions.
- Basic biomedicine: OCT provides repeatable in vivo optical readouts of tissue structure, development and pathology, supporting comparison with molecular sequencing and tissue-model studies at other levels.

## 4. Limits and Risks

- This repository is a survey of public materials. The "potential prizewinner" framing is a topic judgment based on public research visibility, impact and prior sentinel awards; it is not a prize prediction and does not represent an original research conclusion. Priority and parallel publication are not ranked or adjudicated.
- Tissue penetration depth in OCT is limited by scattering and absorption; quantification of deep structures and blood flow remains bounded. Devices, scanning protocols and reading criteria differ, and some clinical conclusions rely on large samples and multicenter validation.
- This repository does not name any living scholar as a confirmed laureate; no Nobel Prize specifically for OCT has been identified in public sources, so no prize attribution is made.
- The cloud runtime has no Lean toolchain or Mathlib cache, so a passing `lake build` is not guaranteed; `sorry` does not represent a completed proof.
- Unverified institutional affiliations, years or figures are not speculated; references are the original papers and official sources listed under References.

## 5. References

- Huang D, Swanson EA, Lin CP, Schuman JS, Stinson WG, Chang W, Hee MR, Flotte T, Gregory K, Puliafito CA, Fujimoto JG. Optical Coherence Tomography. *Science* 254(5035):1178–1181 (1991). DOI: 10.1126/science.1957169. https://www.science.org/doi/10.1126/science.1957169
- Lasker Foundation. The 2023 Lasker-DeBakey Clinical Medical Research Award: James G. Fujimoto, David Huang, Eric A. Swanson — OCT for rapid detection of diseases of the retina. https://laskerfoundation.org/winners/optical-coherence-tomography/
- MIT Institute for Medical Engineering & Science. James Fujimoto, Eric Swanson, and David Huang win Lasker Award. https://imes.mit.edu/news-events/james-fujimoto-eric-swanson-and-david-huang-win-lasker-award
- OHSU News. David Huang, M.D., Ph.D., receives Lasker Award for transformative imaging technology (2023-09-21). https://news.ohsu.edu/2023/09/21/david-huang-m-d-ph-d-receives-lasker-award-for-transformative-imaging-technology
- PMC review. Optical coherence tomography: when a picture is worth a million words. https://pmc.ncbi.nlm.nih.gov/articles/PMC10702586/
- Clarivate. Clarivate Reveals Citation Laureates 2026 Recognizing Transformative Scientific Breakthroughs (Physiology or Medicine: Fujimoto, Huang, Swanson, OCT). https://ir.clarivate.com/news-events/press-releases/news-details/2026/Clarivate-Reveals-Citation-Laureates-2026-Recognizing-Transformative-Scientific-Breakthroughs/default.aspx
- MIT Alumni Association. Inventor Recalls Eye Imaging Breakthrough. https://alum.mit.edu/slice/inventor-recalls-eye-imaging-breakthrough

## 6. Repository Structure

- `README.md`: this Chinese summary.
- `README.en.md`: English version aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 open-proposition stub (namespace `NobelDaily`, theorem closed by `sorry`).
- `lakefile.toml`: Lake configuration; default target and lean_lib named `NobelDaily`.
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore`: ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`, `/.lakebuild`.
- `CHANGELOG.md`: 0.1.0 initial entry (bilingual).

## 7. License

The content of this repository is provided under the Apache-2.0 license. The Lean stub and documentation are formalization scaffolding; when citing others' research, the original papers listed in References prevail.
