RNA is not only the template, its the Final product also that acts as regulators, structural support and Ribozymes
Proteins that work together in the same biological pathway are often encoded on entirely different chromosomes.

**differential gene expression**. is necessary
RNA is single stranded ofcourse allowing it fold into 3d conformations unlike DNA

Unlike replication, where entire molecule is unzipped and copied, in transcription as rna polymerase moves, new RNA strand immediately displaced allowing the DNA to wrap again - helix reformation

because of this, new polymerases can bind on promoter again even before the first one has finished, Moving at a rate of roughly **50 nucleotides per second**, a single gene can churn out over **1,000 transcripts in an hour**.

this allows the cell to generate rnas very quickly

|**Feature**|**RNA Polymerase**|**DNA Polymerase**|
|---|---|---|
|**Primer Requirement**|**No primer needed.** Can start a chain from scratch.|**Requires a primer** (usually RNA) to begin synthesis.|
|**Error Rate**|~1 in $10^4$ nucleotides (Higher)|~1 in $10^7$ nucleotides (Lower)|
|**Processivity**|Must finish what it starts; cannot "drop" the strand and restart.|Can synthesize in segments (Okazaki fragments).|
|**Substrate**|Ribonucleoside triphosphates (ATP, UTP, CTP, GTP).|Deoxyribonucleoside triphosphates (dATP, dTTP, dCTP, dGTP).|

RNA is more error prone simply because it is not that important

Interestingly RNA polymerase and DNA polymerase are not closely related in their structure, Convergent Evolution
but they both use Mg2+ at the active site, essential for linking nucleotides together

there are different types of RNAs

#### Types of RNAs
mRNA - disposable instructtion sent to ribosome

non coding rnas:

|**RNA Type**|**Full Name**|**Primary Function**|
|---|---|---|
|**rRNA**|Ribosomal RNA|Forms the core structure of the ribosome and catalyzes protein synthesis.|
|**tRNA**|Transfer RNA|Acts as an adaptor; matches specific amino acids to the codons in mRNA.|
|**snRNA**|Small Nuclear RNA|The "machinery" of the spliceosome; directs the removal of introns from pre-mRNA.|
|**snoRNA**|Small Nucleolar RNA|Helps process and chemically modify rRNAs.|
Regulator and protectors RNAs:

- **miRNA & siRNA:** Short regulatory RNAs that can seek out and destroy specific mRNAs or block their translation, effectively "muting" a gene.
- **piRNA:** Specifically protects the germ line (sperm and egg cells) by silencing "jumping genes" (transposons) that could cause harmful mutations.
- **lncRNA:** Long noncoding RNAs, a vast and still largely mysterious category involved in everything from scaffolding to the epigenetic silencing of entire chromosomes.

mRNAs only make up **3–5%** of a cell's total RNA. The vast majority is **rRNA**, the structural "hardware" of the factory.

# Core
Each transcribed segment of DNA is called a transcription unit.

in eukaryotes: one gene, one mRNA, A transcription unit is a distinct instructure for a single protein

in bacteria : polycistronic transcription units
This allows the bacteria to coordinate the production of several proteins that work together (e.g., all the enzymes needed to digest a specific sugar) with a single "on/off" switch.


## Bacteria
![[Pasted image 20260502183534.png]]
### Initiation
- When the core enzyme binds with the **$\sigma$ factor**, it becomes a "holoenzyme." The $\sigma$ factor has a specific affinity for the **promoter**—a DNA sequence located just before the start of a gene.
It doesn't unzip the DNA to "read" the inside; instead, the $\sigma$ factor recognizes chemical signatures on the **outside** of the double helix. which is called consensus seqeunces basically the chemical  structure and topology of that region, sigma factor wants to bind at

**Consensus Sequences:** While individual promoters vary, they usually have these regions: the **-10 box** (Pribnow box) and the **-35 box**. These are the specific landing pads for the $\sigma$ factor.

Pirbnow box is rich in A-T Nucleotides , this region is easier for the polyemerase to melt it

obv consensus sequences is a thing we made, each promoter is different its just this specific nucleotides appeared the most at this position

![[Pasted image 20260502184300.png]]
this is the real data
pribnow box is TATAAT (again it could be different as well)
![[Pasted image 20260502184355.png]]

- Strong Promoters have sequences that matches consensus very closely, they are generally in front of housekeeping genes
- weak promoters have some deviations, usually for regulatory proteins or rare enzymes

Promoter doesnt just give start point, its also a directional arrow, bbecause -10 is always upstream of -35
so transcription can 3' to 5' adding new RNA at 3' chain
![[Pasted image 20260502184853.png]]
theres usually no overlap as well between genes, although directon may differ

### Scrunching and Abortive Initation
The transition from "standing still" to "moving forward" is not smooth; it involves a mechanical struggle known as **scrunching**.

1. **Opening the Bubble:** The polymerase unwinds ~10 nucleotides to create the **transcription bubble**.
    
2. **Scrunching:** The polymerase stays locked to the promoter but "pulls" the downstream DNA into itself. This creates physical tension (like winding up a spring).
    
3. **Abortive Initiation:** Often, the tension is too high, and the polymerase "spits out" a short RNA fragment (less than 10 nucleotides) and starts over.
    
4. **Escape:** Eventually, the stress from scrunching provides enough energy for the polymerase to break its grip on the promoter, discard the $\sigma$ factor, and begin the **elongation phase**.
### Elongation
it just elongates bro

but as it elongates, postive supercoiling happens up ahead
**Bacteria (DNA Gyrase):** Bacteria take a more proactive engineering approach. **DNA Gyrase** uses ATP to actively "pump" **negative supercoils** into the DNA.

so when positve supercoiling happens it compensates for that


### Termination
Transcription continues at a high speed (~50 nucleotides/sec) until the polymerase hits a **terminator** sequence.

- **The Signal:** The terminator is a specific sequence (inverted repeat) in the DNA that, when transcribed into RNA, causes the RNA to fold into a structure (often a hairpin) that physically yanks the RNA out of the polymerase's active site. hairpin is imeddiately followed by string of U's and A-U base pair is the weakest

- **Reset:** The core enzyme dissociates from the DNA and is immediately ready to bind a new $\sigma$ factor and find another promoter.


## Eukaryotes
![[Pasted image 20260502185156.png | 800]]

in bacteria we had $\sigma$ factor, here we have general transcription factors **GTFs** , these factos are labelled TFII (transcription factor for polymerase II)

in eukaryotes we have more variety of consensus sequuences 

|**Element**|**Name**|**Recognized By**|**Location**|
|---|---|---|---|
|**BRE**|TFIIB Recognition Element|**TFIIB**|Upstream of TATA|
|**TATA**|TATA Box|**TBP (TFIID)**|~25-30 bp upstream|
|**INR**|Initiator|**TFIID**|At start point ($+1$)|
|**DPE**|Downstream Promoter Element|**TFIID**|~30 bp downstream|



despite many years the catalytic core of RNA polymerase has remained conserved between bacteria and humans
![[Pasted image 20260502185439.png]]
green is common, grey is eukaryotic specific

unlike bacteria, eukaryotic DNA is tightly wounded around histones
so before transcription we need Chromatin Modelling complexes to loosen the DNA


for the next section watch hussain biology videos for animation along with this
### before Initiation

![[Pasted image 20260502191837.png | 800]]

**A. Transcriptional Activators**
These proteins bind to **enhancers**—DNA sequences that can be thousands of base pairs away from the gene they regulate. They act like "scouts" that actively recruit the polymerase and GTFs to the correct location.

**B. The Mediator Complex**
The **Mediator** is a massive protein bridge. It coordinates the signals between the distant activators, the polymerase, and the GTFs. It essentially acts as the "central processor," integrating multiple regulatory inputs to decide whether transcription should proceed.

**C. Chromatin-Modifying Enzymes**
Since eukaryotic DNA is locked in nucleosomes, the machinery cannot even see the promoter without help.
- **Chromatin Remodeling Complexes:** Use ATP to physically slide or eject nucleosomes to "expose" the DNA.
- **Histone-Modifying Enzymes:** Chemically "mark" the histones to signal that a region should be opened or closed.


obviously once this pre initiation step is complete, initiaton step goes on and only the RNA polymerase moves on leaving all the massive proteins behind

### Initiation
- **TFIID & TBP:** The process starts here. The **TATA-binding protein (TBP)** subunit of TFIID recognizes the **TATA box** (a sequence rich in T and A).
- **Physical Distortion:** When TBP binds to the TATA box, it creates a sharp "kink" in the DNA. This structural change acts as a physical landmark that recruits the rest 
- **The Assembly Cascade:** Following TFIID, other factors like TFIIB, TFIIE, TFIIH, and TFIIF arrive in a specific order.
- **TFIIH (The Powerhouse):** This factor is particularly crucial because it contains a **helicase** (to unzip the DNA) and a **kinase** (to chemically modify the polymerase and "kick-start" it into elongation mode).

![[Pasted image 20260502185729.png]]


The phosphorylation of the CTD by TFIIH at the Serine 5 of heptad repeats, is the point of no return. This chemical change causes the polymerase to:
1. **Release its grip** on the general transcription factors.
2. **Tighten its grip** on the DNA template.
3. **Transition** from the "initiation mode" to the "elongation mode."

The phosphorylated tail also acts as a scaffold that recruits other enzymes. These enzymes "hitch a ride" on the tail and perform RNA processing (capping, splicing, and polyadenylation) as the RNA transcript emerges from the polymerase.

### Elongation
here RNA polymerase must overcome both physical barriers (chromatin) and topological stress (supercoiling).

- **Elongation Factors:** These proteins latch onto the polymerase shortly after it leaves the promoter. They act like "traction control," preventing the polymerase from falling off (dissociating) when it hits difficult DNA sequences or physical obstacles.

- **Histone Chaperones:** These act as a "demolition and reconstruction" crew. They partially disassemble the nucleosome octamers just in front of the moving polymerase and immediately reassemble them behind it.

- **Chromatin Remodeling Complexes:** Some of these ATP-driven machines travel with the polymerase to "rescue" it if it becomes stalled by a particularly tight stretch of chromatin.

- **Topoisomeras**: as the polymerase moves it creates, positive supercoiling ahead which is relived by TopoIsomerase I , and it also creates negative supercoiling behind but that is useful to next initiation

![[Pasted image 20260502192458.png | 800]]

### Termination

### Pre-mRNA to mature mRNA
1. **5' Capping:** A modified guanine nucleotide is added to the "front" of the RNA. This protects the transcript from degradation and acts as a signal for **nuclear export**.
	![[Pasted image 20260502200032.png]]
	![[Pasted image 20260502200103.png]]

2. **RNA Splicing:**  **introns**—are  removed, and the coding **exons** are stitched together.

3. **3' Polyadenylation:** A long tail of adenine nucleotides (the poly-A tail) is added to the "back."

but these steps doesnt happen one after the other, 
as the polymerase moves the enzymes hitch on the CTD tail platform and does these 3 stuff

this also ensures that the mRNA is intact ath both ends before allowed to leave nucleus 

#### RNA 5' capping
when the Ser5 gets phosporylated at RNA poly II tail CTD, the trio of enzymes are loaded
- **Phosphatase:** Removes the terminal phosphate from the 5' end of the new RNA.
    
- **Guanyl Transferase:** Adds a GMP molecule in a **5'-to-5' reverse linkage**. This is a rare chemical bond in biology; since exonucleases are designed to chew up 5'-to-3' or 3'-to-5' bonds, this "inverted" nucleotide acts like a protective cap on a pen, making the end invisible to degradative enzymes.
    
- **Methyl Transferase:** Adds a methyl group to the newly attached guanine.

since RNA poly I and III lack this CTD tail they never recieves a cap

Cap function is protection and end identification for exporting out
and point as the start site for translation factors

as the polyermase moves further down, now Ser 2 is phosphorylated and Ser 5 is dephosphorylated

now Splicing proteins hitch the Tail
![[Pasted image 20260502200545.png | 600]]

#### Splicing
whats the use of Introns? -> 
- introns act as safe zones for recombination, we can recombinate without breaking exons, having more novel proteins 
- alternative splicing

many proteins looks like patchwork of domains
there are various types of Introns as well 
Group I introns, Group II introns, BHB Intron


two successive **transesterification** reactions.

1. **The Lariat Formation:** A specific adenine nucleotide in the intron (the "branch point") attacks the 5' splice site. This cuts the sugar-phosphate backbone of the RNA at the start of the intron and covalently links the 5' end of the intron to the adenine, forming a loop or **lariat**.

2. **Exon Joining:** The now-free 3'-OH end of the first exon attacks the 3' splice site. This joins the two exons together and releases the intron lariat, which is eventually degraded.

![[Pasted image 20260502221938.png | 700]]

Transesterfication rxn = phoshoryl transfer
these are energy neutral but spliceosome consume lot of ATPs to ensure accuracy
first the 2' OH of adenine does a nucleophiclic attack (this nucelotide is called branch *branch point*) on the phosphate at 5' splice site, replacing the phosphate bone and cutting the backbone essentially and attaching new backbone

now again the 3' OH does another nucleophilic attack, creating new phosphorate bond and remove the intron phosphate bond

complexity of spliceosome is necessary because if we pasted by one off that will add frame shift mutation

**Misconception** : Splicing happens in a single central location
it actually happens co-transcriptionally as the RNA is being made
cell actually creates transcription and splicing mini factories

these are transient aggregates made using scaffold proteins
CTD also acts as a scaffold
The cell can even regulate gene expression simply by moving a gene _into_ or _out of_ one of these active factory zones.

by grouping 15,000 active genes into just a few thousand of these sites, the cell creates a high local concentration of RNA Polymerase II and spliceosomes, effectively turning these spots into highly efficient assembly lines.
![[Pasted image 20260503003231.png]]

##### Spliceosome
it is made of snRNAs (small nuclear RNAs)- U1, U2, U4, U5, U6
**snRNPs** When these RNAs are packaged with their seven protein subunits

- **U1 snRNA:** Specifically base-pairs with the **5' splice site** (the GU-rich region).

- **U2 snRNA:** Base-pairs with the **branch point** sequence. Interestingly, U2 forces the branch point **Adenine** to "bulge out," leaving its 2'-OH exposed and ready to perform the first nucleophilic attack.

consensus sequence which these snRNAs look for 
![[Pasted image 20260502224450.png | 700]]
- 5' site
- branch point
- 3' site
obv consensus sequuences varies from intro to intron, but the cell has mechanism to avoid fake sequences

the fact that these is done by RNA molecules and not proteins suggest that splicing is an ancient process, likely dates back to *RNA world* a time in evolution history where RNA performed both the work of DNA and Proteins

note : distance between 5' site and branch point can be huge, but distnace between 3' site and branch point is short, ensuring that when lariat is formed, second exon is close enough to join both of them

![[Pasted image 20260502224753.png]]

- so where is it using ATP, transesterification doesnt require any new atp
	its when U1 identifies snRNP and binds and when later, U4/U6 comes and replaces U1 it uses ATP, it does to double check 
	and to assemble the Spliceosome like breaking U4-U6 so U6 can bind to U2 

	the rearrangements that take place in the spliceosome create the active sites for the two transesterification reactions. These two active sites are created, one after the other, and only after the splicing signals on the pre-mRNA have been checked several times. This orderly progression ensures that splicing accidents occur only rarely

	after lariat comes off, the machinary is still on lariat so to remove the snRNAs we need ATP

**crazy shit is** RNA is catalysing here although proteins and rna makes splicesome, main catalysers are RNA molecules

- post splicing, Exon Junction Complex is attached as a marker, if there are introns -> No EJC -> cant go out of nuclear

###### How does we avoid errors in splicing
because introns are so huge, no wonder we can find similar consensus sequences  

we should expect- exon skipping and use of cryptic splice sites 

so we have 2 strategies, 
- since the machinary is riding the tail, the moment RNA emerges it latches on to it, so it can kinda keep track of exon and intron as it will see the next 3' site
- **exon definition** : since exon size is much smaller (150 nucleotides) SR proteins mark off the splicing sites at 5' and 3', this marking happens as the RNA is being synthesized
- hnRNPs bind to intro sequences to help distinguish even more

however the actual splicing can take place later 
![[Pasted image 20260502230132.png]]


###### Chromatin structure affects RNA splicing
very counter intuitive but nucleosomes are like speed bumps, giving pause giving SR proteins and rest to recognize exon as it emerges

the velocity of polymerase deterimines which splice sites are seen first, if fast it may lead to skipping of exon 
it might transcribe a second or third exon before the first one has been properly defined, leading the machinery to accidentally skip a coding segment.


###### plasticity 
splicing is very flexible, even if some mutation happens it might just skip some exon 

the splicing machinery has evolved to pick out the best possible pat- tern of splice junctions, and if the optimal one is damaged by mutation, it will seek out the next best pattern, and so on

example of *Beta thalassemia*
![[Pasted image 20260503041342.png]]

although this also causes major diseases like cystic fibrosis, parkinosons disease

out of all point mutations around 10% causes abberant splicing

also many times the cell regulates the splicing patterns so that different forms of the protein are produced at different times and in different tissues

##### Why RNA instead of Protien in spliceosomes as catalytic sites: RNA world Hypothesis
precision base pairing, recognition of 5' and 3' sites is easiest achive through RNA - RNA base pairing

splicing likely originated as self-splicing, like the RNA formed and it spliced itself 

why lariat though? why not just cut and paste in one step, 
By forming a lariat, the intron is physically tethered and bent. This keeps the 5' exon and the 3' exon in extremely close proximity, ensuring they find each other for the second step rather than drifting away and leaving a broken RNA strand.

if we see little before where we had RNA only splicing we can see some observations
###### Group I Introns
These are found in _Tetrahymena_ and some bacteria. They don't form a lariat. Instead, they use a free-floating **Guanosine** cofactor to start the reaction.

###### Group II Introns
These are the direct ancestors of our spliceosome. They form a **lariat** exactly like our pre-mRNA splicing. In our cells, the "snRNAs" (U1, U2, etc.) are essentially the "broken-off" functional pieces of an ancient Group II intron that are now delivered to the site of action by the spliceosome machinery.



#### RNA 3' Poly Adenylation
Signals of end of gene is marked in DNA, when they are transcribed they get activated
- AAUAAA signal recognised by CPSF factor
- CA : actual site of cleavage
- GU rich element further downstream recognised by CstF 

![[Pasted image 20260503000101.png]]

both CPSF and CstF hop on the C-terminal tail of RNA poly II
immediately after cleavage an enzyme called Poly A Polymerase (PAP) adds around 200 nucleotides
this polymerase doesnt require ant DNA it just adds A

![[Pasted image 20260503000542.png]]


but the polymerase is still on the DNA even after RNA has been cut off, and right now its creating another RNA but this is never capped so an exonuclease riding on the polymerase tails catches this unprotected end and starts degrading it until it reaches the RNA poly II and releasing it from the DNA 

its like a torpedo hitting ship

role of *Poly A Binding Proteins* , these proteins bind to the poly A tail to protect the 3' end and as a marker for export-ready

### Export of mRNA
for export
it should have these positive markers
- Cap-Binding Complex (CBC)
- Exon Junction Complexes (EJCs
- PolyA-Binding Proteins
- Nuclear Transport Receptors These are the "escorts" that physically move the mRNA through the pore

it should not have these negative markers
- snRNP Proteins:
- hnRNPs (Heterogeneous Nuclear Ribonuclear Proteins)

if they have these then Nuclear Exosome degrades them 

5' cap first goes through the Pore using energy
and as it goes through it shed the factors and picks up transport receptors
in the cytosol these also sheds and then translation factors comes in 

![[Pasted image 20260503001215.png]]
the introns of other genes, especially those encoding ribosomal proteins. They are
synthesized by RNA polymerase II and processed from excised intron sequences.

### rRNA
this entire process takes place in Nucleolus

most synthesized by RNA poly I, which lacks the CTD found in Poly II explaining why rRNA are not capped or polyadenylated

ribosomes = 18s, 5.8s, 28s, 5s

Three of the four eukaryotic rRNAs (18S, 5.8S, and 28S) are initially synthesized as one giant **45S precursor** transcript.

first it undergoes some modifications 
- methylation
- pseudoidylation (nucleotides are converted to PsuedoUridine)

5s is made by RNA poly III with no modifications

this modification works like Glue helps rna to fold into precise 3d shape

but which nucleotides to modify? **snoRNAs** guides in this

#### Nucleolus 
it uses Phase seperation unlike membranes
because the assoociation is so tight and proximity is very close, it allows human cell to churn out 10 million ribosomes per generation

it has rRNA genes, precursor rRNAs, snoRNPs, ribosomal proteins, helicases and GTPases

it forms when mutliple DNA containining rRNA genes gather in one spot to form it 

**building a ribosome**
step 1: 45s rRNA is transcribed and cleaved in nucleolus
step 2: ribosomal proteins are coded in nucleoplasm and exported 
step 3: these proteins are translated in cytoplasm and imported back in

![[Pasted image 20260503002621.png]]

> nucleolus also processes stuff for many non coding RNAs


Nucleolus is Red dyed
![[Pasted image 20260503003428.png]]
#### Cajal bodies (Arrows)
there are more membrane less sub compartments based on phase seperation

this is where snRNPs (spliceosomes) and snoRNPS(guide for rRNA modification) undergo their final polishing

snRNAs also get recycled here for next round of splicing

because of this concentration cell can assemble a U4/U6 snRNP much faster

#### Interchromatin Granule Clusters (Speckles) (GREEN)
- These "speckles" store mature snRNPs and other splicing factors.
- **Dynamic Supply:** When a specific part of the genome becomes highly active and needs more splicing machinery, the factors are recruited from these speckles to the site of transcription.

