
- Fixed: speaking Telugu to Guidy sometimes did nothing at all. Guidy now hears Telugu (and other Indian languages) and answers in the same language.

Developer notes: an empty live transcript now waits for the language detector before "nothing heard"; TranscriptScriptRepair rewrites a detected Indian language from Devanagari into its own letters; speaksANonEnglishLanguage sends every utterance through the detector while the conversation isn't English. Build 17.
