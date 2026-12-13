# How this repository was made

Each decision was fetched from the source named in README, at a paced rate; its text was converted to Markdown without changing the wording and committed as one file and one commit, dated (author date and the `In-force:` trailer) by the day it was decided, with `Source:` naming the page it came from. Built with Lexifina's private build tools; to check a decision, open the URL in its `Source:` trailer.

LiberLII decisions: `Lexifina's build scriptslr_liberlii.py` (cdx, fetch, build): the Internet Archive CDX of liberlii.org/lr/cases/LRSC/, one kept-alive session at a 15-second gap, text from the archived HTML; dated by the decision's own "Decided" line, else the decision date LiberLII records; protected cases left out.
