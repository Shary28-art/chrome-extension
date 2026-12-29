# BioLab.run File Explorer — Documentation Usability Notes & Facts

**Source reviewed:** [File explorer and viewers — BioLab.run Docs](https://docs.biolab.run/workspaces/file-explorer/)

*(Quotes below are copied verbatim from the official documentation markdown at `https://docs.biolab.run/workspaces/file-explorer.md`.)*

---

## Deliverable 2: Three Confusing Points for New Users

### 1. Conflicting rules for plain `.vcf` and missing `.tbi` note in the Viewers table

- **Confusing wording / behavior:**
  - In the **Viewers** table:
    > "`.vcf`, `.vcf.gz` | A table, with **Summary** and the genome browser beside it, and **By region** when it is compressed. See [Summaries](#summaries) and [By region](#by-region)."
  - In the **Genome browser** section:
    > "A `.bam` or `.cram` with its index beside it (`.bai`, `.crai`), a `.vcf.gz`, `.gvcf.gz`, `.bed.gz`, `.bedgraph.gz` or `.gtf.gz` with its `.tbi`, a bigWig, bigBed or TDF file, and a `.seg`, `.bedpe`, `.maf`, bedGraph or wig file up to 20 MB open in IGV on the **Genome browser** tab, against the hg38 reference."
- **Why it could confuse a new user:**
  - The Viewers table implies that both plain `.vcf` and compressed `.vcf.gz` open in the genome browser, and it does not mention a `.tbi` index requirement for `.vcf.gz` (even though the `.gvcf.gz` row a few lines below explicitly states *"with its `.tbi` **By region** and the genome browser"*).
  - When the user scrolls to **Genome browser**, only `.vcf.gz` *with its `.tbi`* is listed—leaving new users unsure whether an uncompressed `.vcf` or an unindexed `.vcf.gz` will actually open in IGV.
- **Suggested clearer wording / improvement:**
  - Update the `.vcf`, `.vcf.gz` row in the **Viewers** table to match the precision of the `.gvcf.gz` row:
    > "`.vcf`, `.vcf.gz` | A table and **Summary**. When compressed (`.vcf.gz`) with its `.tbi` index beside it, also **By region** and **Genome browser** (IGV)."
  - *(If plain `.vcf` files do open in IGV under a size limit, add `.vcf` explicitly to the **Genome browser** sentence with that limit.)*

---

### 2. Ambiguous `.txt` routing and unspecified extensions for "peak files", "pictures", and compressed FASTQ variants

- **Confusing wording / behavior:**
  - In the **Viewers** table:
    > "`.tsv`, `.csv`, `.txt` tables | A plain table first; switch to **Sheet** for a spreadsheet view, or **Text** for the raw file."
    > "`.json`, `.log`, `.md`, other text | Text, with line numbers."
    > "`.bed`, `.bed.gz`, bedGraph and peak files | **Regions**: metrics, plots and a search of the regions, with the table, text and the genome browser beside them. See [BED files](#bed-files)."
    > "`.fastq`, `.fq`, `.fastq.gz` | **Reads** first: a summary of the first reads, with **Text** beside it. See [Summaries](#summaries)."
  - In the **Find by kind** section:
    > "The kinds are: reads (FASTQ), alignments, variants, regions and tracks, references, indexes, metrics, reports and pictures, tables and data, pipeline files and logs, and archives."
- **Why it could confuse a new user:**
  - A new user cannot predict from a file name alone:
    - whether a `.txt` file will open as a table or as line-numbered text (no delimiter/header criterion is described);
    - which extensions count as "peak files" (for example, `.narrowPeak`, `.broadPeak`, or `.gappedPeak`);
    - whether `.fq.gz` is supported alongside `.fastq.gz` (since `.fq` and `.fastq.gz` are listed, but `.fq.gz` is omitted);
    - which image formats count as "pictures" (mentioned in **Find by kind** and **Archives**, yet absent from the **Viewers** table).
- **Suggested clearer wording / improvement:**
  - List exact supported file extensions for peak files, bedGraph files, images/pictures, and `.fq.gz` (if supported), or explicitly state when they are not supported.
  - Add one sentence explaining how `.txt` files are classified (for example, whether delimited `.txt` files with consistent columns open as **Table** while free-form `.txt` files open as **Text**).

---

### 3. Conflicting file-size limits for `.maf` (20 MB vs. 48 MB / first 8 MB)

- **Confusing wording / behavior:**
  - In the **Viewers** table:
    > "`.seg`, `.bedpe`, `.maf` | A table, and the genome browser. These files are read whole, up to 20 MB. A `.maf` also has a **Summary**."
  - In the **Summaries** section:
    > "A VCF or MAF up to 48 MB is counted whole, in your browser. Of a larger one only the first 8 MB is counted, which holds the first chromosomes, and the page says so."
  - In the **Genome browser** section:
    > "and a `.seg`, `.bedpe`, `.maf`, bedGraph or wig file up to 20 MB open in IGV on the **Genome browser** tab, against the hg38 reference."
- **Why it could confuse a new user:**
  - A user with a 30 MB `.maf` file sees two different maximum sizes on the same page: **20 MB** for reading whole (table and genome browser) and **48 MB** for counting whole (summary). It is unclear whether a 30 MB `.maf` opens with only **Summary** available, truncates silently, or fails in the **Table** and **Genome browser** tabs.
- **Suggested clearer wording / improvement:**
  - State the limit per tab clearly in the **Viewers** table and **Summaries** section, e.g.:
    > "`.seg`, `.bedpe`, `.maf` | **Table** and **Genome browser** (read whole, up to 20 MB). A `.maf` also has a **Summary** tab (counts whole up to 48 MB; larger files count only the first 8 MB)."

---

## Deliverable 3: Documentation Facts Used to Build the Widget

Every rule implemented in [`index.html`](index.html) is grounded in the exact documentation quotations below from `https://docs.biolab.run/workspaces/file-explorer/`.

1. **General file actions in the explorer**
   - Fact: Every file in the explorer offers Open, Download, and a Google Cloud console link.
   - Quote: `"Each file has **Open**, **Download**, and a link to the same object in the Google Cloud console."`

2. **Tabular files (`.tsv`, `.csv`, `.txt` tables)**
   - Fact: `.tsv`, `.csv`, and `.txt` tables open as a plain table first, with **Sheet** and **Text** views.
   - Quote: `"| `.tsv`, `.csv`, `.txt` tables | A plain table first; switch to **Sheet** for a spreadsheet view, or **Text** for the raw file. |"`

3. **Spreadsheet size limits**
   - Fact: Tables exceeding spreadsheet limits (cell > 40,000 characters or row > 16,384 columns) open as Table and Text only.
   - Quote: `"A table that a spreadsheet cannot hold, such as one with a cell longer than 40,000 characters or a row wider than 16,384 columns, opens as Table and Text only; the page says why."`

4. **Excel workbooks (`.xlsx`)**
   - Fact: `.xlsx` workbooks open as a plain table first, then **Sheet** or **Workbook**.
   - Quote: `"| `.xlsx` workbooks | A plain table first, then **Sheet** or **Workbook**. |"`

5. **Text files (`.json`, `.log`, `.md`, other text)**
   - Fact: `.json`, `.log`, `.md`, and other text files open as text with line numbers.
   - Quote: `"| `.json`, `.log`, `.md`, other text | Text, with line numbers. |"`

6. **VCF files (`.vcf`, `.vcf.gz`)**
   - Fact: `.vcf` and `.vcf.gz` open as a table with **Summary** and genome browser beside it, plus **By region** when compressed.
   - Quote: `"| `.vcf`, `.vcf.gz` | A table, with **Summary** and the genome browser beside it, and **By region** when it is compressed. See [Summaries](#summaries) and [By region](#by-region). |"`

7. **VCF and MAF summary size limits**
   - Fact: VCF or MAF files up to 48 MB are counted whole in the browser; larger ones count only the first 8 MB.
   - Quote: `"A VCF or MAF up to 48 MB is counted whole, in your browser. Of a larger one only the first 8 MB is counted, which holds the first chromosomes, and the page says so."`

8. **Compressed gVCF files (`.gvcf.gz`, `.g.vcf.gz`)**
   - Fact: `.gvcf.gz` and `.g.vcf.gz` open as a table with **Summary**, and with `.tbi` also support **By region** and genome browser.
   - Quote: `"| `.gvcf.gz` and `.g.vcf.gz` | A table, **Summary**, and with its `.tbi` **By region** and the genome browser. |"`

9. **Plain `.gvcf` mentioned under Summaries**
   - Fact: The **Summaries** section references both plain and compressed `.gvcf`, although plain `.gvcf` is not listed in the main **Viewers** table.
   - Quote: `"- **Summary** (`.vcf`, `.gvcf`, plain or compressed): the number of variants, SNVs, insertions and deletions, Ti/Tv, variants by chromosome, quality, FILTER, and for each of the first 20 samples the het, hom and missing genotypes and mean depth."`

10. **Alignment files (`.bam`, `.cram`)**
    - Fact: `.bam` and `.cram` open on **Header** first and open IGV on **Genome browser** when their companion index is beside them.
    - Quote: `"| `.bam`, `.cram` | **Header** first: sample, read groups, reference build, the programs that made it and the contigs. **Genome browser** opens IGV when the index is beside it. See [Summaries](#summaries). |"`

11. **Alignment header and IGV read window details**
    - Fact: Alignment headers read the first 1 MB (or 8 MB if long), reference build comes from chr1 length, non-gzip CRAM headers show a notice, and IGV draws reads only around 30 kb or narrower.
    - Quote: `"- **Header** (`.bam`, `.cram`): read from the first 1 MB, or 8 MB when the header is long, without reading any reads. The reference build is named from the length of chr1 (GRCh38 or GRCh37). A CRAM whose header is compressed with something other than gzip says so; open it in the genome browser instead."`
    - Quote: `"- Reads draw only when the window is about 30 kb or narrower."`

12. **FASTQ reads (`.fastq`, `.fq`, `.fastq.gz`)**
    - Fact: `.fastq`, `.fq`, and `.fastq.gz` open on **Reads** summary first with **Text** beside it (up to 200,000 reads from the first 1 MB; mate check for R1/R2).
    - Quote: `"| `.fastq`, `.fq`, `.fastq.gz` | **Reads** first: a summary of the first reads, with **Text** beside it. See [Summaries](#summaries). |"`
    - Quote: `"- **Reads** (FASTQ): the first reads, up to 200,000 from the first 1 MB: read lengths, mean quality along the read, Q30, GC and N, and the share of reads that run into a common adapter (Illumina TruSeq, Nextera, small RNA, poly-A). For an R1 or R2 file it also checks that the mate file beside it starts with the same read names in the same order."`

13. **HTML reports (`.html`)**
    - Fact: `.html` reports open as a quick preview or **Open in new tab**.
    - Quote: `"| `.html` reports | A quick preview, or **Open in new tab** for the full report. |"`

14. **BED, bedGraph, and peak files**
    - Fact: `.bed`, `.bed.gz`, bedGraph, and peak files open on **Regions** with Table, Text, and genome browser beside them; plain BED is read whole up to 48 MB and compressed BED up to 48 MB compressed.
    - Quote: `"| `.bed`, `.bed.gz`, bedGraph and peak files | **Regions**: metrics, plots and a search of the regions, with the table, text and the genome browser beside them. See [BED files](#bed-files). |"`
    - Quote: `"A plain BED file is read whole up to 48 MB, and a compressed one up to 48 MB compressed; a larger file is described from its beginning, and the page says so."`

15. **Genome browser (IGV) formats and companion indexes**
    - Fact: `.bam`/`.cram` (`.bai`/`.crai`), `.vcf.gz`/`.gvcf.gz`/`.bed.gz`/`.bedgraph.gz`/`.gtf.gz` (`.tbi`), bigWig/bigBed/TDF, and `.seg`/`.bedpe`/`.maf`/bedGraph/wig (up to 20 MB) open in IGV against hg38.
    - Quote: `"A `.bam` or `.cram` with its index beside it (`.bai`, `.crai`), a `.vcf.gz`, `.gvcf.gz`, `.bed.gz`, `.bedgraph.gz` or `.gtf.gz` with its `.tbi`, a bigWig, bigBed or TDF file, and a `.seg`, `.bedpe`, `.maf`, bedGraph or wig file up to 20 MB open in IGV on the **Genome browser** tab, against the hg38 reference."`

16. **FASTA reference files (`.fa`, `.fasta`, `.fna`, compressed or not)**
    - Fact: `.fa`, `.fasta`, and `.fna` (compressed or not) open as text and support **By region** (up to 100,000 bases) with `.fai` (plus `.gzi` when compressed).
    - Quote: `"| `.fa`, `.fasta`, `.fna`, compressed or not | Text, and **By region** with its `.fai`. |"`
    - Quote: `"- **FASTA**: the bases of the place, up to 100,000, with their GC share, a reverse complement switch and a copy button. It needs the `.fai` beside the file, and the `.gzi` too when the file is compressed. `samtools faidx` makes them."`

17. **Other bgzip-compressed tables**
    - Fact: Other bgzip-compressed tables (e.g., dbNSFP, CADD) open in **By region** (up to 5,000 overlapping rows) with a `.tbi` index.
    - Quote: `"| Other tables compressed with bgzip, such as dbNSFP or CADD | **By region**, with its `.tbi`. |"`
    - Quote: `"- **Tables compressed with bgzip** (`.vcf.gz`, `.bed.gz`, dbNSFP and others): the rows that overlap the place, up to 5,000. It needs the `.tbi` beside the file, which `tabix` makes."`

18. **Parquet files (`.parquet`)**
    - Fact: `.parquet` opens as **Rows**, 1,000 at a time, with columns and types.
    - Quote: `"| `.parquet` | **Rows**, 1,000 at a time, with the columns and their types. |"`

19. **NumPy arrays (`.npy`, `.npz`)**
    - Fact: `.npy` and `.npz` open as **Arrays**, showing shape, type, and first values.
    - Quote: `"| `.npy`, `.npz` | **Arrays**: the shape, type and first values of each. |"`

20. **Self-indexed genomic tracks (`.bw`, `.bb`, `.tdf`)**
    - Fact: bigWig (`.bw`), bigBed (`.bb`), and `.tdf` open on details first, then the genome browser, and carry their own index.
    - Quote: `"| bigWig (`.bw`), bigBed (`.bb`), `.tdf` | Their details first, then the genome browser. They carry their own index. |"`

21. **Whole-file genomic tracks (`.seg`, `.bedpe`, `.maf`)**
    - Fact: `.seg`, `.bedpe`, and `.maf` open as a table and genome browser (read whole up to 20 MB); `.maf` also has **Summary**.
    - Quote: `"| `.seg`, `.bedpe`, `.maf` | A table, and the genome browser. These files are read whole, up to 20 MB. A `.maf` also has a **Summary**. |"`

22. **Index files (`.bai`, `.crai`, `.tbi`, `.fai` and other indexes)**
    - Fact: Index files show the name of the file each one indexes with a link to open it.
    - Quote: `"| `.bai`, `.crai`, `.tbi`, `.fai` and other indexes | The name of the file each one indexes, with a link that opens it. |"`

23. **Picard and GATK metrics (`*_metrics`)**
    - Fact: Picard and GATK `*_metrics` files open on **Metrics** first (tables and histogram charts), with **Text** beside it.
    - Quote: `"| Picard and GATK `*_metrics` | **Metrics** first: each section a table, a histogram drawn as a chart, with **Text** beside it. |"`

24. **MSIsensor2 `.score` and Nextflow `.command.*`**
    - Fact: MSIsensor2 `.score` and Nextflow `.command.*` files open as text or a table.
    - Quote: `"| MSIsensor2 `.score`, Nextflow `.command.*` files | Text or a table. |"`

25. **Supported archives (`.zip`, `.tar`, `.tar.gz`, `.tgz`, `.tar.zst`)**
    - Fact: `.zip`, `.tar`, `.tar.gz`, `.tgz`, and `.tar.zst` open on **Contents** as a searchable tree without unpacking; `.zip` lists immediately (encrypted files cannot be opened), while tar/compressed tar stops after 20 seconds or 4 GB unpacked.
    - Quote: `"| `.zip`, `.tar`, `.tar.gz`, `.tgz`, `.tar.zst` archives | **Contents**: the files inside, as a tree you can search, without unpacking the archive. |"`
    - Quote: `"- **`.zip`** keeps a table of contents at its end, so it lists at once, however large it is, and a file inside opens straight away."`
    - Quote: `"- **`.tar.gz`**, **`.tgz`** and **`.tar.zst`** have no table of contents. To list one, BioLab.run reads it from the start, and stops after 20 seconds or 4 GB unpacked."`
    - Quote: `"- **`.tar`** is read the same way, but a file inside opens without reading the files before it."`
    - Quote: `"A link inside an archive is listed but not followed, and a file whose name would point outside the archive (`../`) is listed but not opened. Encrypted files in a `.zip` are listed and cannot be opened."`

26. **Unsupported archives (`.tar.bz2`, `.tar.xz`, `.7z`, `.rar`)**
    - Fact: `.tar.bz2`, `.tar.xz`, `.7z`, and `.rar` cannot be listed in the portal yet and must be downloaded.
    - Quote: `"- **`.tar.bz2`**, **`.tar.xz`**, **`.7z`** and **`.rar`** are not listed yet: download them to open them."`
