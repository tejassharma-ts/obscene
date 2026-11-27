# obscene

A small C tool that cleans profanity out of text files.

It loads a list of obscene words from `profanity_en.csv` into a **trie**, then reads your file word by word. Any word found in the trie is overwritten in place with a mask character (`*` by default). Matching is case-insensitive.

```
$ cat notes.txt
this is a damn test file, what the hell

$ ./obscene notes.txt -r#

$ cat notes.txt
this is a #### test file, what the ####
```

## Run locally

You need `gcc` and `make`.

```bash
git clone https://github.com/tejassharma-ts/obscene.git
cd obscene
make
./obscene <file_to_clean>          # mask with *
./obscene <file_to_clean> -r#      # mask with #
```

> **Heads up:** the file is edited in place, so try it on a copy first. Run it from the repo folder, since it looks for `profanity_en.csv` in the current directory.
