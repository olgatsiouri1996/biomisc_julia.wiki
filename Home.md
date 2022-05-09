# **biomisc_julia**
collection of miscellaneous command line bioinformatic scripts written in julia for speed
## **Depedences:**
1. [julia](https://julialang.org/) 1.6.6 or later
2. [FASTX](https://juliahub.com/docs/FASTX/ZwJmk/1.1.3/)
3. [BioSequences](https://juliahub.com/docs/BioSequences/i7zyu/2.0.5/) for the _**sequence_statistics**  and **argparse_equivalents**_ folders
4. [BioStructures](https://juliahub.com/docs/BioStructures/l62VN/0.11.5/) for the _**argparse_equivalents/pdb_corner**_ folder
5. [ArgParse](https://argparsejl.readthedocs.io/en/latest/argparse.html#) for the _**argparse_equivalents**_ folder
6. [Pandas](https://github.com/JuliaPy/Pandas.jl) for the _**text_manipulation**_ folder
7. [Plots](https://juliahub.com/ui/Packages/Plots/ld3vC/1.9.1) for contact and distance map creation scripts in _**argparse_equivalents/pdb_corner**_ 
8. [Bio3DView](https://nbviewer.jupyter.org/github/jgreener64/Bio3DView.jl/blob/master/examples/tutorial.ipynb) & [Blink](https://github.com/JuliaGizmos/Blink.jl) for `pdb_3d_chain.jl` & `pdb_3d_structure.jl` (run the scripts using `julia -i` to open a gui window with the structure)
9. [Measures](https://github.com/JuliaGraphics/Measures.jl) for `pdb_to_ramachandran.jl` & `pdb_to_ramachandran_chain.jl`
10. [DelimitedFiles](https://docs.julialang.org/en/v1/stdlib/DelimitedFiles/) for `extract_seqs_from_fasta.jl` & `remove_seqs_from_fasta.jl`