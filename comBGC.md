
comBGC is a tool that can be used to combine the results of the prediction tools deepBGC, GECCO, and antiSMASH for detecting bionsynthetic gene clusters (BGCs). It combines the results of all three tools and adds different filters, so only high quality BGCs are included. Additionally, the datasets undergo a merging step that compares all BGCs on the same contig, filtering out overlapping ones while retaining the larger BGC. This process removes redundancy and integrates the results of the prediction tool, ensuring that no duplicate BGCs are included in the final table. The final table exclusively displays non-duplicated, high-quality BGCs, ensuring that each BGC appears only once. It provides essential information, such as the prediction tool used and product class, in a clear and concise format.

---
### ⚙️ Installation
To install comBGC, first create a Conda environment:
    
    conda create -n combgc
    conda activate combgc

Then, install comBGC using pip:

    pip install combgc


---
### 💻 Using comBGC
To run comBGC and parse the results of multiple BGC prediction tools into a single table you need to specify diffent parameters which can be displayed with using `-h`/`--help` :

    combgc --help

Using `--help` gives you an overview of all parameters that can be modified, of which `-i`, `-o`, and `--cores` are required.

**Required Parameters**
| Parameter        | Description                                         |
|------------------|-----------------------------------------------------|
| `-i`, `--input`   | Path(s) to input files from antiSMASH, deepBGC, or GECCO (**required**) |
| `-o`, `--outdir`  | Directory for comBGC output (**required**)           |
| `--cores`         | Number of CPU cores to use (**required**)            |

**Filtering Options**
| Parameter        | Description                                         |
|------------------|-----------------------------------------------------|
| `--min_length`    | Minimum length [bp] of a BGC to keep (**default: 3000 bp**) |
| `--contig_edge`   | Exclude BGCs within X bases of contig edges (**default: 2 bp**) |

**Metadata Options**
| Parameter        | Description                                         |
|------------------|-----------------------------------------------------|
| `--sample_metadata`| Path to a TSV file containing sample metadata        |
| `--contig_metadata`| Path to a TSV file containing contig metadata        |

**General & Debugging**
| Parameter        | Description                                         |
|------------------|-----------------------------------------------------|
| `-h`, `--help`    | Show help message and exit                           |
| `-v`, `--version` | Display version number                               |
| `-vv`, `--verbose`| Increase verbosity of output                         |


**Example Usage**

    combgc \
    -i tests/antismash_example/ECO010-megahit/ECO010-megahit.gbk \
       tests/deepbgc_example/ECO010-megahit/ECO010-megahit.bgc.tsv \
       tests/gecco_example/ECO010-megahit/ECO010-megahit.clusters.tsv \
    -o ./output/ --cores 10


---
### 📊 Output Interpretation & Interactive Exploration
The final output of comBGC is a structured table containing high-quality, non-duplicated BGCs, ensuring each BGC appears only once. The table integrates results from multiple prediction tools, applying filters and merging overlapping clusters.

<img width="1178" alt="Example_combgc_output" src="https://github.com/user-attachments/assets/d298ba0e-43f8-41e6-ba9d-f74a572a4c6b" />

#### Understanding the merging step
One of the key steps in comBGC is the merging of overlapping BGCs. If multiple prediction tools detect BGCs on the same contig and their coordinates overlap, the tool selects the largest BGC and merges the overlapping entries into a single entry. The merged column indicates how many predictions were combined into that final BGC.

Example:
* A BGC with merged = 3 means that three overlapping BGCs from different tools (e.g., antiSMASH, GECCO, and deepBGC) were consolidated into one non-redundant entry.

### 🖥️ Exploring Results with comBGC-Interface
In addition to the command-line functionality, comBGC provides a graphical user interface (GUI) called [comBGC-Interface](https://github.com/tomrichtermeier/comBGC-Interface), which allows users to visually explore and filter their BGC prediction results.

📌 Key Features of comBGC-Interface:  
&nbsp;&nbsp;&nbsp;&nbsp; ✅ Upload the final output file from comBGC for interactive exploration  
&nbsp;&nbsp;&nbsp;&nbsp; ✅ Filter BGCs based on specific criteria, such as product class  
&nbsp;&nbsp;&nbsp;&nbsp; ✅ View the table with all high-quality, non-redundant BGCs  
&nbsp;&nbsp;&nbsp;&nbsp; ✅ Generate graphs summarizing BGC distributions, product classes, and tool contributions  
&nbsp;&nbsp;&nbsp;&nbsp; ✅ Locally installable and runs using Python  

📖 For detailed instructions check the official [comBGC-Interface](https://github.com/tomrichtermeier/comBGC-Interface) repository

---
### Authors
💡 Developed by: Tom Richtermeier [@tomrichtermeier](https://github.com/tomrichtermeier)  
🔬 Supervised by: Anan Ibrahim [@Darcy220606](https://github.com/Darcy220606)  
🏆 Credits: Jasmin Frangenberg [@jasmezz](https://github.com/jasmezz) - Initial work on the project  

---
### Funding
This project was funded by Werner Siemens Foundation grant ‘Palaeobiotechnology’

![wss](https://github.com/user-attachments/assets/407efe38-318a-4ab9-9e28-b15b872e823a)

