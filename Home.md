Welcome to the EPP622-Structural-Variants wiki!

Re-do the Cher Brave SV workflow from lab, but against the whole genome instead of chromosome 9 alone, and interpret what changes.

# What to do:

- Use the Cher Brave read set.
- Start from the already-trimmed reads from the lab. Do not re-run fastplong.
- Map the trimmed reads to the whole genome with minimap2 (in the lab you mapped only to chromosome 9).
- Generate mapping statistics from the resulting BAM. Put the full path to the stats file in your wiki.
- Call structural variants on that BAM with cuteSV.
- Generate statistics on the VCF. Put the full path to the stats file in your wiki.
- Deliverables

- Wiki documentation of the full workflow
- Stats from bam file.
- Stats from vcf file.
- A table comparing chromosome 9 results from lab vs. whole-genome results
# Reflection (~150 words; no minimum, but answer all questions):
- Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.
- How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?
- This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.
