for translation we use an adpator consisting of tRNA molecules
we have anticodon on one side and the other side we have 3' End carrying an Amino acid

four major "arms":
1. **Anticodon Arm:** Contains the three-nucleotide sequence that matches the mRNA
2. **Acceptor Arm:** The 3' end (always ending in the sequence **CCA**) where the amino acid is covalently attached.
3. **D Arm and T Arm:** Help in the recognition process by the enzymes that load the amino acids.

-sequences like `5'-GCUC-3'` and `5'-GAGC-3'` pair to create the arms 
![[Pasted image 20260503052748.png]]
#### wobble hypothesis
While the first two positions of the codon require strict Watson-Crick base-pairing ($A-U$, $G-C$), the third position (the "wobble" position) is more flexible.

G -> can pair with C or U on the mRNA
I (inosine) -> can pair with A, C or U
![[Pasted image 20260503052654.png]]

#### production of mature tRNA
tRNA splicing is distinct, No Lariat, direct cut and paste
specific endonucleases recognize the Bulge Helix Bulge motif or the folded tRNA and physically snip out the intron
RNA Ligase seals the two remaining exons together
if the folding is incorrect it never gets spliced and instead gets degraded

theres a lot of modification in tRNA's Nucelotides
- Inosine(I) created by deaminating Adenosine for wobble base
- **Pseudouridine ($\Psi$) and Dihydrouridine (D):** These help stabilize the core of the L-shaped molecule or prevent unwanted base-stacking.
	this help in aminoacyl-tRNA synthetase

![[Pasted image 20260503052916.png]]

#### aminoacyl -tRNA synthetase
so there is one specific synthetase for each amino acids
if A **leucyl-tRNA synthetase** it must ignore all 19 other AA and grab leucine
linking an AA to a tRNA requires ATP, this stores the energy so when we are elongating the polypeptide chain of proteins, energy comes from tRNA-Amino acid bond

for some bacteria: A single synthetase might put the "wrong" amino acid on a tRNA (e.g., putting Glutamate on a tRNA meant for Glutamine). A second, specialized enzyme then comes in and chemically modifies the attached amino acid _while it is still on the tRNA_ to turn it into the correct one.

so they use less synthetase than 20

the synthetase must read the anticodon site and recognize the amino acid accepting arm, also they have *proofreading* capabilties if it picks wrong AA it can edit and snip it off

##### accuracy 
step 1 : Active Site, its the first filter , it is shaped to accomodate correct amino acid, but valine is similar shape to say isoleucine so it might sneak i
![[Pasted image 20260508051456.png]]


step 2 : *hydrolytic editing* 

after the AA is added to the tRNA, enzyme tries to force it into its editing pocket, correct AA will be too large so it stays attached and tRNA goes out, but if it comes inside its hydrolyzed

very similar to DNA polymerase proof reading

- Many synthetases have three specific pockets that perfectly match the shape and charge of the three nucleotides in the tRNA's anticodon.

### Ribosome
its a giant RiboZyme

- the rRNAs form the dense functional core of the ribosome and the proteins are like molecular clue to stabalize them
the active site of the Large subunit -> *Peptidyl transferace center (PTC)* has no protein near its only RNA catalysis, 

- unlike tranditional protein enzymes that uses ionizable side chains (Histidine) to give and take protons the 23rRNA catalyzes by forming a highly structural pocket that holds the reactant in exact orientation

- ribsoome being a ribozyme is big proof for *RNA world Hypothesis*, It suggests that ancient cells were once run entirely by RNA, and when those cells eventually "invented" proteins, they used their existing RNA machinery to build them. We are essentially walking, talking proof of an ancient RNA-based existence.

- interestingly, tRNA also catalyzes its own reaction

small subunit : job is matching tRNAs anticodons
large subunit : catalysis, forges the peptide bond between amino acids


it has 4 vital binding sites
- mRNA binding site
- the A site (Aminoacyl-tRNA) this is the entry site, holds the incoming tRNA
- the P site (Peptidyl-tRNA) holds the tRNA that is currently attached to growing polypetide chain
- the E site (Exit) this is ejection site

|**Feature**|**Bacterial Ribosome (70S)**|**Eukaryotic Ribosome (80S)**|
|---|---|---|
|**Speed**|**~20 amino acids/sec** (High-speed)|**~2 amino acids/sec** (Precision)|
|**RNA Content**|3 rRNA molecules|4 rRNA molecules|
|**Protein Content**|~55 proteins|~80 proteins|
|**Structure**|Compact|Larger, with extra "expansion" segments|

![[Pasted image 20260503084035.png]]

#### Polymerization 
Proteins are always synthesized starting from the **N-terminus** (amino end) and finishing at the **C-terminus** (carboxyl end).

**The Activated Head:** The entire growing protein chain is actually attached to a single tRNA (this complex is called a **peptidyl-tRNA**). The bond holding the chain to the tRNA is "activated" and high-energy.

![[Pasted image 20260503054222.png]]

this reaction is catalyzed by *peptidyl transferase*, resulting in 
step 3 the P site being empty then ribosome shifts, large subunit moves forwards relative to mRNA 

step 4: finally the small subunit catches up and it ejects the spent tRNA from the E site



![[Pasted image 20260503084403.png]]

### Elongation Factors
In bacteria, these are **EF-Tu** and **EF-G** (known as **EF1** and **EF2** in eukaryotes). These proteins use **GTP hydrolysis** to act like molecular switches.

by spending GTP these factors ensure ribosomes moves forward and dont jitter or move backward, they also speed up the translation process

**EF-Tu** main job is to escort aminoacyl-tRNA to the A site, 

- when it comes to the small subunit's 16s rRNA, if its matches 16sRNA binds tightly triggering EF-Tu to hydrolyze its GTP and leave, else EF-Tu keeps binding and drags it out if it was wrong molecule
	![[Pasted image 20260503121526.png]]
- **Kinetic Proofreading** even after EF-Tu leaves theres a built in delay before next AA can be added, incorrect tRNA vibrate off during this short waiting period

**EF-G** is the translocater, once peptide bond is formed it hydrolyzes GTP to help in moving the **small subunit** to undergo a rotation and then a forward slide, essentially the 4th step (small subunit catches up)

if the mistake does slip through then the P site would be a bad fit causing A as well to be a bad fit, ribosome can then trigger Release factors to degrade the protein 

![[Pasted image 20260503121644.png]]

you need 4 GTP to make 1 bond, that is sucessfull addition 
![[Pasted image 20260503121856.png]]
every time theres an error we use more ATPs to edit it and correct it 
Protein synthesis is a very expensive process to get high speed, efficient and accurate products

### Initiation
The rate of this step is thus one determinant of the rate at which any particular protein will be synthesized

all protein synthesis begins with the Codon AUG, however it doesnt use a standard methionine tRNA, instead a specialised initiator **Met-tRNAi** complex which binds directly to P site instead of A site
in bacteria (its fMet -> N-fromylmethionine)
this Met is clipped off by later by some proteases


#### eukaryotes
**Cap Recognition:** The small ribosomal subunit, already loaded with the initiator tRNA and **eukaryotic initiation factors (eIFs)**, binds to the **5' methyl-guanosine cap**.

**The Search:** Powered by **ATP-dependent helicases**, the small subunit "scans" down the mRNA (5' to 3') looking for the first AUG.

**Leaky Scanning:** If the first AUG is surrounded by a "weak" sequence context (not similar to the **consensu consensus**: `5'-ACCAUGG-3'`), the ribosome might skip it. This "leaky scanning" allows a single mRNA to produce different versions of a protein (e.g., one with a localization signal and one without).

 **Completion:** Once the AUG is found, the eIFs dissociate, and the large subunit clamps down to form the complete 80S ribosome.

![[Pasted image 20260503123651.png]]

![[Pasted image 20260503134933.png]]
![[Pasted image 20260503134946.png]]

#### Prokaryotes
it sees for **Shine-Dalgarno** sequence since they dont have the 5' cap end, this sequence physically pairs up with the 16srRNA of the small subunit and aligs the AUG into P site

![[Pasted image 20260503123835.png]]


*polycistronic mRNAs*: single mRNA strand can contain multiple different genes, each with its own start and stop signal. This is a massive efficiency boost for operons where several related enzymes need to be made simultaneously.

![[Pasted image 20260503135008.png]]
### Termination
the three stop codons (**UAA, UAG, and UGA**) do not have matching tRNA,. Instead, they act as a "blank space" that allows a different class of proteins to enter the ribosome.

- **Molecular Mimicry:** Proteins called **Release Factors (RFs)** recognize these stop codons. Interestingly, these proteins are shaped remarkably like a tRNA. This "molecular mimicry" allows them to fit perfectly into the **A site**, even though they aren't made of RNA.
![[Pasted image 20260508053757.png]]

one a release factor binds to the A site, it adds an H2O at the end of chain at peptidyl-tRNA, which subsequently breaks the bond between peptidyl-tRNA and protein at the P site

as the protein is being built, it doesnt bunch up in ribosome, it geos through a specialized exit tunnel in the large subuit, simple structure like alpha helices can form in here, it is kind of made non sticky like hydrophilic and hydrophobic both?

### Polyribosomes or Polysomes
its a single mRNA molecule with multiple ribosomes being translated simulatenously

this speeds up multiple protein synthesis very quickly

bacteria since there is no nuclear envelope, ribosome begin translating as its being transcribed

Eukaryotic translation is physically separated from transcription by the nucleus, but it uses a geometric trick to stay fast.

- **The mRNA Circle:** As we saw in initiation, proteins bound to the **5' Cap** interact with proteins on the **3' Poly-A Tail**.
    
- **Rapid Recycling:** This circular configuration means that when a ribosome finishes translation and dissociates at the 3' end, its subunits are physically dropped off right back near the 5' end. This significantly increases the local concentration of ribosomal subunits where they are needed most: the start codon.

![[Pasted image 20260503124730.png]]


### Deviation in Genetic Code
- Evolutionary Drift:
	In _Candida albicans_, the codon **CUG**—which almost every other life form reads as **Leucine**—is read as **Serine**. This is a permanent change in the "lookup table" of that organism's translation machinery.

	Mitochondira drift away a lot, **AUA** means **Methionine**, while in the rest of your cell, it means **Isoleucine**.

- **Recoding**
	a codon is changed on the fly, example is **selenocysteine**
	it takes UGA stop codon UGA codon- the mRNA contains a specific secondary structure (a hairpin loop) called a **SECIS element** (Selenocysteine Insertion Sequence).  **The Result:** When the ribosome hits a UGA _and_ detects the SECIS signal nearby, it "recodes" the stop signal into a codon for Selenocysteine.


> *Note*: since eukaryotic and prokaryotic ribsoome differs, antibiotic we use dont affect us

### quality control mechanisms
#### nonsense-mediated mRNA decay (NMD)
![[Pasted image 20260503131504.png]]

it is designed to detect premature stop codons (non sense codons) that appear in middle o gene mayeb because of bad splicing

- **The Markers (EJCs):** When an mRNA is spliced in the nucleus, proteins called **Exon Junction Complexes (EJCs)** are deposited exactly where the introns were removed.

- **The Sweeper:** As  ribosome moves down the mRNA, it knocks off every EJC it encounters.

- **The "Passed Inspection" Scenario:** In a healthy mRNA, the real stop codon is in the **last exon**. Therefore, by the time the ribosome hits the stop codon and stalls, it has already plowed through all the EJCs. The mRNA is deemed "safe."
    
- **The "Failed Inspection" Scenario:** If there is a mutation or a splice error, a stop codon might appear early. If the ribosome hits a stop codon while EJCs are **still attached** further down the line, a "red alert" is triggered.

it recruits UpF proteins which rapidl degrade the mRNA 

because of this NMD, cell can explore different alternative splicing and still be safe - evolutionary significance


so after this is folding (which we are not covering, chaperons and stuff) essentially to fold, we need Post translational modifications like *glycosilation, phosphorylation, acetylation* etc 

![[Pasted image 20260503132137.png]]


# protein degradation
## proteosome
- **The Tag:** A chain of **Ubiquitin** molecules, specifically linked at **Lysine 48 (K48)**.
    
- **The E3 Ligase:** This is the critical enzyme that identifies abnormal proteins. It looks for "degrons"—exposed hydrophobic patches that should normally be buried inside a folded protein.
    
- **The Logic:** If an E3 ligase finds an exposed hydrophobic segment, it assumes the protein is misfolded and glues a ubiquitin chain onto it.

- **The Tag:** A chain of **Ubiquitin** molecules, specifically linked at **Lysine 48 (K48)**.
    
- **The E3 Ligase:** This is the critical enzyme that identifies abnormal proteins. It looks for "degrons"—exposed hydrophobic patches that should normally be buried inside a folded protein.
    
- **The Logic:** If an E3 ligase finds an exposed hydrophobic segment, it assumes the protein is misfolded and glues a ubiquitin chain onto it.


it is basically Ubiquitin Proteasome degradation system