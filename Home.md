Welcome to the pymaf wiki!

Take exons bed file as input and return transcripts fasta sequence extracted from MAF file
    Usage: python ~/tools/pys/pymaf/exonsBedGtfToFasta.py
    -i input_exons.bed # input exons bed file
    -p bed/gtf #input file type, if not specified this will be infered from file name
    -t temp_transcript_catMAF_dir # if specified will skip maf file that already exist (size>1), if not specified will put in tempfile folder
    -m maf files directory # multiz MAF files dir (chr1.maf.gz ... chrY.maf.gz)
    -o output_fasta_dir # the dir for transcripts fasta output
    -c exons_bed_to_fasta_cmds.sh # output .sh cmd file, without this argument cmds will be excuate automatically
    -s mm10,.../all/multiz60way29mammal/multiz100way58mammal # species, default is keep all species.
       multiz60way29mammal means 29mammals, multiz100way58mammal means 58mammals(see below).
       Please note that not all species' data will exist for every maf file
    -g yes/no # only keep good MAF files that is at least have another two species' seq longer than 1/10 of reference species (the first species)
    -d yes/no # delete temporary files, default is yes
    -z yes/no # the input MAF in .maf.gz (yes, default) file or .maf (no)
    -v 0/1/2 # verbose level default is 1, 0 means nothing, 2 is detail.