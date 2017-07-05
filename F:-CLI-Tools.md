### Where?
There are three available tools in the client-perl directory nested inside the service-gfe-submission directory created for you following a ```git clone``` command: **seq2gfe**, **fasta2gfe**, and **hml2gfe**. Each tool uses the feature-service and the gfe-service.
You can specify which feature-service and gfe-service to use. Without specifying they will default to [feature.nmdp-bioinformatics](https://feature.nmdp-bioinformatics.org/) and [gfe.b12x.org](https://gfe.b12x.org/)

#### Installing the Tools
1. Clone this services repository
```
git clone https://github.com/nmdp-bioinformatics/service-gfe-submission.git
```
2. Change to the client-perl directory nested inside the service-gfe-submission directory that was just created for you.
```
cd service-gfe-submission/client-perl
```
You should see the _Makefile.PL_ file following an ```ls``` command

3. Install the cpanm and all the perl dependencies
```
curl -LO http://xrl.us/cpanm && perl cpanm --notest --installdeps .
```
4. Run _make test_ and _make install_
```
perl Makefile.PL && make && make test && make install
```
***
### seq2gfe
seq2gfe is to be used for quickly investigating a particular sequence. It is not intended to be used for bulk analysis of sequences.
```
Parameter	Description
-s/–seq	        Raw sequence text, defaults to STDIN
-u/–url	        URL for service, default is gfe.b12x.org
-l/–locus	Gene locus
-v/–verbose	Flag for running in verbose
-h/–help	Flag for returning the Perl POD
```
##### Example Command
```
seq2gfe --seq GACGGCAAGGATTACATCGCCCTGAACGAGGACCTGCGCT \
CTTGGACCGCGGCGGACATGGCGGCTCAGATCACCAAGCGCAAGTACCTGCGCT -l HLA-A > seqtest1.gfe.csv
cat GACGGCAAGGATTACATCGCCCTGAACGAGGACCTGCGCTCTTGGACCGC \
GGCGGACATGGCGGCTCAGATCACCAAGCGCAAGTACCTGCGCTCTTGGACCGC | seq2gfe -l HLA-A > seqtest1.gfe.csv
```
***
### fasta2gfe
```
Parameter	Description
-f/–fasta	Fasta file, defaults to STDIN
-u/–url	        URL for service, default is gfe.b12x.org
-l/–locus	Gene locus
-v/–verbose	Flag for running in verbose
-h/–help	Flag for returning the Perl POD
```
##### Example Commands
```
fasta2gfe --fasta t/resources/fastatest1.fasta -l HLA-A > fastatest1.gfe.csv
cat t/resources/fastatest1.fasta | fasta2gfe -l HLA-A > fastatest1.gfe.csv
```
***
### hml2gfe
```
Parameter	Description
-i/–input	Input HML File
-u/–url	        URL for service, default is gfe.b12x.org
-m/–hml	        Flag for returning results in HML file
-v/–verbose	Flag for running in verbose
-h/–help	Flag for returning the Perl POD
```
##### Example Commands
```
hml2gfe --input t/resources/hmltest1.HML > hmltest1.gfe.csv
hml2gfe --input t/resources/hmltest1.HML --hml > hmltest1.gfe.HML
```