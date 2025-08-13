# 🧬 Computational Approaches to Influenza Vaccine Development

## 📌 Overview
This repository contains a computational pipeline for identifying and evaluating the **Hemagglutinin (HA) protein (Chain A)** of the influenza virus as a potential vaccine candidate.  The workflow includes **sequence retrieval, physicochemical analysis, structural prediction, antigenicity & allergenicity assessment**, and **3D modeling**.

---

## 📖 Background
Influenza is a highly contagious respiratory disease caused by RNA viruses. Frequent **antigenic drift and shift** make vaccine development challenging.  
The **HA protein** plays a crucial role in viral entry and immune recognition, making it a prime target for vaccine design.  
Using computational biology tools, this study evaluates HA's suitability for vaccine development.

---

## 🛠 Methodology Workflow
1. **Sequence Retrieval** – NCBI Protein Database  
2. **Physicochemical Analysis** – [ProtParam](https://web.expasy.org/protparam/)  
3. **Secondary Structure Prediction** – [PSIPRED](http://bioinf.cs.ucl.ac.uk/psipred/)  
4. **Disulfide Bond Prediction** – [DiANNA](http://clavius.bc.edu/~clotelab/DiANNA/)  
5. **Antigenicity Prediction** – [VaxiJen v2.0](http://www.ddg-pharmfac.net/vaxijen/VaxiJen/VaxiJen.html)  
6. **Allergenicity Assessment** – [AllerTOP v2.0](https://www.ddg-pharmfac.net/AllerTOP/)  
7. **3D Structure Prediction** – [trRosetta](https://yanglab.nankai.edu.cn/trRosetta/)  

---

## 📊 Results

### Table 1 – Target Protein Details
| Protein | Accession ID | Locus | PDB |
|---------|--------------|-------|-----|
| Chain A, Hemagglutinin | 8TP2_A | 8TP2 | 8TP2 |

**FASTA Sequence:**  
MAIIYLILLFTAVRGDQICIGYHANNSTEKVDTILERNVTVTHAKDILEKTHNGKLCKLNGIPPLELGDCSIAGWLLGNPECDRLLSVPEWSYIMEKENPRDGLCYPGSFNDYEELKHLLSSVKHFEKVKILPKDRWTQHTTTGGSRACAVSGNPSFFRNMVWLTKKGSNYPVAKGSYNNTSGEQMLIIWGVHHPNDETEQRTLYQNVGTYVSVGTSTLNKRSTPDIATRPKVNGQGGRMEFSWTLLDMWDTINFESTGNLIAPEYGFKISKRGSSGIMKTEGTLENCETKCQTPLGAINTTLPFHNVHPLTIGECPKYVKSEKLVLATGLRNVPQIESRGLFGAIAGFIEGGWQGMVDGWYGYHHSNDQGSGYAADKESTQKAFDGITNKVNSVIEKMNTQFEAVGKEFSNLERRLENLNKKMEDGFLDVWTYNAELLVLMENERTLDFHDSNVKNLYDKVRMQLRDNVKELGNGCFEFYHKCDDECMNSVKNGTYDYPKYEEES


---

### Table 2 – Physicochemical Characteristics
| Parameter | Result |
|-----------|--------|
| Number of amino acids | 506 |
| Theoretical pI | 5.84 |
| Molecular weight | 57066.40 |
| Negatively charged residues (Asp+Glu) | 65 |
| Positively charged residues (Arg+Lys) | 55 |
| Total atoms | 7916 |
| Instability index | 31.89 (Stable) |
| Aliphatic index | 73.56 |
| GRAVY | -0.532 |

---

### Table 3 – Antigenicity Prediction
| Threshold | Score | Result |
|-----------|-------|--------|
| 0.4 | 0.4612 | Probable Antigen |

---

### Allergenicity Assessment
- **Prediction:** Non-Allergenic  
- **Closest Match:** sp\|Q9H799\|CE042_HUMAN – Uncharacterized protein C5orf42

---

## 📷 Figures
#### Fig. 1 - Workflow of vaccine designing
<img width="1153" height="636" alt="Screenshot (673)" src="https://github.com/user-attachments/assets/f4a33112-c046-479b-b5ad-f2af13d0d058" />

#### Fig. 2 – Secondary Structure Prediction (PSIPRED)
<img wi<img width="1351" height="584" alt="Screenshot (671)" src="https://github.com/user-attachments/assets/37fa1349-52bb-4eca-83f4-54f417215c4d" />

#### Fig. 3 – Membrane Topology Prediction (MEMSAT)
<img width="1351" height="584" alt="Screenshot (671)" src="https://github.com/user-attachments/assets/0d5e577e-386d-4036-9405-bf6928c78eda" />

#### Fig. 4 – Amino Acid Type Distribution
<img width="1443" height="474" alt="Screenshot (672)" src="https://github.com/user-attachments/assets/eb354efd-44e0-4c4c-8bcb-b33e6c78bb8b" />

#### Fig. 5 – LDDT Confidence Graph (trRosetta)
<img width="646" height="558" alt="Screenshot (674)" src="https://github.com/user-attachments/assets/f9a974a8-e269-4fdb-8299-afe41de324bd" />

#### Fig. 6 – Predicted 3D Structure (trRosetta)
<img width="706" height="441" alt="Screenshot (675)" src="https://github.com/user-attachments/assets/ec65b963-4cc7-4d18-99e0-ebef4829cac5" />

#### Fig. 7 – Predicted Inter-Residue Distances and Orientations
<img width="1780" height="336" alt="Screenshot (676)" src="https://github.com/user-attachments/assets/4f0e2209-b19b-4ab1-8400-29ccbde9b48a" />

---

## 📦 Tools & Resources
- **NCBI Protein Database**
- **ProtParam**
- **PSIPRED**
- **DiANNA**
- **VaxiJen v2.0**
- **AllerTOP v2.0**
- **trRosetta**

---

