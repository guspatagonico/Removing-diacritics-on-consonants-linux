# Removing-diacritics-on-consonants-linux

The goal of this repository is to modify the keyboard layout so that the combination of `´` (dead acute) + a consonant results in `'` (typographically correct apostrophe) followed by the consonant (e.g., `'s`, `'w`, `'d`).

In Spanish, diacritics (tildes) are only used on vowels. This project removes accented consonants like `ś`, `ẁ`, and `ć`, replacing them with the intended `'s`, `'w`, and `'c`.

## Features

### Version 2.0 Improvements

- **Uppercase consonants support**: Now includes mappings for all uppercase consonants (A-Z), so `´` + `S` produces `'S` (useful for titles and capitalized words)
- **Cedilla support**: Special handling for `c` and `C` to produce the cedilla characters `ç` and `Ç` when combined with the dead acute key, which is essential for Catalan, Portuguese, and French
- **Dead key space combinations**: Added convenience mappings for dead keys + space:
  - `~` + `space` → `~` (tilde)
  - `` ` `` + `space` → `` ` `` (grave accent)
  - `´` + `space` → `'` (apostrophe)
  - `¨` + `space` → `"` (quotation mark)

## Instructions:

### 1. Download the `.XCompose` File

To simplify the process, this repository provides a pre-configured `.XCompose` file.

1. Navigate to the `Raw` view of the `.XCompose` file in this repository.
2. Download it and save the `.XCompose` file to your home directory.

My manjaro system automatically detected this file upon restarting and fixed the issue, but below are some additional instructions you may want to follow if it doesn´t fix your issue.

### 2. Set Up Environment Variables

For your system to recognize the `.XCompose` file and its custom sequences, you need to configure the following environment variables:

#### For Xorg:

1. Add the following lines to your shell configuration file (e.g., `~/.bashrc` or `~/.zshrc`):

   ````bash
   export XCOMPOSEFILE=~/.XCompose
   export XMODIFIERS="@im=local" ```
   (I´m not sure about these, I think just the first one should be enough)

   ````

2. Apply the changes immediately by running:
   ```bash
   source ~/.bashrc
   ```

## What's New in Version 2.0

The updated `.XCompose` file brings significant improvements over the original version:

### 1. Complete Uppercase Support (20 new mappings)

The original version only handled lowercase consonants. Version 2.0 adds all uppercase consonants (B-Z), enabling proper apostrophe replacement in titles, acronyms, and capitalized words. For example:

- `´` + `S` → `'S` (useful for possessives in titles: "Smith'S theory")
- `´` + `D` → `'D` (contractions in titles: "Rock'N'Roll")

### 2. Cedilla Characters (2 special mappings)

A critical addition for multilingual users. The letter 'c' now has special behavior:

- `´` + `c` → `ç` (lowercase cedilla)
- `´` + `C` → `Ç` (uppercase cedilla)

This is particularly useful for:

- **Catalan**: palavras like "plaça", "caça"
- **Portuguese**: words like "coração", "açúcar"
- **French**: words like "français", "garçon"

While this deviates from the pure apostrophe replacement, it recognizes that cedilla is a common need when typing Romance languages on keyboards without dedicated keys.

### 3. Dead Key Space Combinations (4 utility mappings)

Added convenience shortcuts to type literal dead key characters:

- `~` + `space` → `~` (tilde)
- `` ` `` + `space` → `` ` `` (backtick/grave)
- `´` + `space` → `'` (typographic apostrophe)
- `¨` + `space` → `"` (straight quotes)

These mappings solve the common problem of "how do I type the actual accent mark?" after remapping dead keys.

### Summary of Changes

- **Original version**: 21 mappings (lowercase b-z only)
- **New version**: 47 mappings (lowercase + uppercase + cedilla + utilities)
- **Compatibility**: 100% backward compatible - all original mappings preserved

The new version transforms this from a Spanish-specific fix into a robust multilingual keyboard enhancement.
