# README

## Author

Matilde Rinaudo

## Directory Structure

Rinaudo_Matilde_Ass3/
│
├── nltk_data/
│   └── atis-grammar-cnf.cfg
│
├── parse_trees/
│   ├── screen_tree1.png
│   ├── screen_tree2.png
│   └── screen_tree3.png
│
├── CKY_parser.ipynb
├── parsing_results.txt
└── README.md

## Project Instructions

The project implements the CKY algorithm for context-free grammar parsing using Python and NLTK.

The notebook includes:
- a CKY recognizer,
- a CKY parser with backpointers,
- parse tree reconstruction,
- evaluation on the ATIS test corpus.

The original ATIS grammar and test sentences are loaded from the NLTK data package.
The provided CNF grammar used by the parser is included as: "nltk_data/atis-grammar-cnf.cfg"

The program loads the grammar and test corpus, executes the CKY recognizer and parser, reconstructs parse trees, and generates parsing results.
The parsing counts are saved in the file "parsing_results.txt".

The folder parse_trees contains visualizations of the parses for an ATIS sentence with multiple valid parse trees. The images were generated from the notebook; the corresponding visualization cells are commented out in the submitted version to avoid automatically opening tree windows during execution.

## Versions

Python: 3.13.5
NLTK: 3.10.4

## Runtime

All notebook cells execute successfully on my machine without requiring user interaction.

## External Material

- NLTK ATIS grammar
- NLTK ATIS test sentences
- Provided CNF version of the ATIS grammar (atis-grammar-cnf.cfg)