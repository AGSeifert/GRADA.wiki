## What is a Mismatch?
There are INDELS and SNPs implemented:

- In grada_analyze() its the 'agrep -#' option, which can be 1-8 and are a mismatch, a deletion or insertion.
- In grada_analyze_positions its done via 
  - awk: a /(.{0,1}|X.)/ expression (one mismatches per line/read)
  - R: R-internal aregexec() command.  (multiple mismatches per line/read)

## poly-X / Position shift problem:
**THIS IS ONLY APPLYING FOR grada_analyze_positions(method="awk")**

There is a small problem for this example:

> Search "NNN" in "AAAANNNNNNNNN"


- It will return 1 count in grada_analyze() (because lines are counted!)
- without mismatches grada_analyze_positions() will find positions: 5, 8, 11 (no base will be counted doubled, and it will start with the first occourance)
- with 1 mismatch allowed it will find positions: 4, 7, 10 (first possible, not best match!)

### This will always lead to a shift of found positions!

Like in this case. there are 1 count for 1, 2 mismatches right next to each other. This is just because with 2 mismatches an insertion is allowed.

![mismatch_problem](https://user-images.githubusercontent.com/73955527/118510870-a84f9380-b731-11eb-9efc-2710b1face24.png)

## Mismatch  distribution

Sometimes it seems there is a specific distribution in the found seqeuences over the positions of the read. But bear in mind, that if methdod="R" only the first found position will be registered and therefore the following is quite typical:

![mismatch](https://user-images.githubusercontent.com/73955527/118517932-f36ca500-b737-11eb-8f8c-bc233286a457.png)

with the method="awk" this distribution is not there anymore:

![mismatch2](https://user-images.githubusercontent.com/73955527/118519926-dafd8a00-b739-11eb-8fd0-72d25e1d4994.png)
