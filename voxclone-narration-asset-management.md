# VoxClone Narration Asset Management: A Repository Workflow That Survives Handoff

Generated narration is easy to create and surprisingly easy to lose track of. A few episodes later, a repository can contain several versions of the same script, audio files with unclear names, outdated recordings, and no reliable way to determine which MP3 belongs to which line.

The problem is not audio generation. It is asset management.

I use a repository structure that keeps scripts, generated narration, manifests, and release checks separate. The goal is simple: another developer or editor should be able to open the repository, identify the correct audio files, understand their relationship to the script, and prepare an episode without relying on undocumented knowledge from the person who generated them.

## 1. Start With a Predictable Folder Structure

A narration repository should make the purpose of each directory obvious. I avoid mixing source scripts, generated files, and final episode assets in one folder.

Here is a practical starting structure:

```
project/
├── README.md
├── episodes/
│   ├── episode-001/
│   │   ├── script/
│   │   │   ├── master.md
│   │   │   └── glossary.md
│   │   ├── audio/
│   │   │   ├── working/
│   │   │   └── approved/
│   │   ├── manifest/
│   │   │   └── narration.json
│   │   ├── references/
│   │   └── release/
│   └── episode-002/
│       ├── script/
│       ├── audio/
│       ├── manifest/
│       ├── references/
│       └── release/
├── tools/
│   └── validate_manifest.py
└── docs/
    └── audio-workflow.md```

Each directory has a specific responsibility:

- script/ contains the authoritative text and pronunciation notes.

- audio/working/ stores generated files that still need review.

- audio/approved/ contains recordings accepted for production.

- manifest/ connects script segments with their corresponding audio.

- references/ stores approved voice samples or other relevant source material.

- release/ contains the exact assets prepared for delivery.

The distinction between working and approved audio matters. A file existing in the repository does not automatically mean it is ready for publication.

## 2. Use File Names That Explain Themselves

File naming should work without opening the audio player.

I use a consistent pattern:

```
episode-segment-language-voice-version.mp3```

For example:

```
ep001-001-en-US-narratorA-v01.mp3
ep001-002-en-US-narratorA-v01.mp3
ep001-003-en-US-narratorA-v02.mp3
ep001-001-ko-KR-narratorB-v01.mp3```

The components represent:

| Component | Meaning | Example |

| --- | --- | --- |

| Episode | Episode identifier | ep001 |

| Segment | Script line identifier | 003 |

| Language | Language and locale | en-US |

| Voice | Internal voice label | narratorA |

| Version | Revision number | v02 |

I avoid names such as final.mp3, final-new.mp3, or final-approved-2.mp3. These names describe someone's confidence rather than the file's identity.

Version numbers should increase when the audio is regenerated. They should not be reused simply because the replacement sounds similar.

I also avoid putting long script sentences into filenames. Text changes, punctuation changes, and special characters can make those names difficult to maintain.

## 3. Keep the Script-to-Audio Relationship in a Manifest

A folder structure tells people where files live. It does not explain what each file contains.

That is the manifest's job.

For a small project, JSON is a reasonable choice because it is readable by developers and straightforward to process with scripts.

Example:

```
{
  "episode_id": "ep001",
  "language": "en-US",
  "script_version": "v03",
  "segments": [
    {
      "segment_id": "001",
      "script_text": "Welcome to the first episode.",
      "audio_file": "audio/approved/ep001-001-en-US-narratorA-v01.mp3",
      "voice_id": "narratorA",
      "status": "approved"
    },
    {
      "segment_id": "002",
      "script_text": "Today we examine the release process.",
      "audio_file": "audio/approved/ep001-002-en-US-narratorA-v01.mp3",
      "voice_id": "narratorA",
      "status": "approved"
    }
  ]
}```

The important detail is that segment_id remains stable even when the script text changes.

This makes it possible to identify a recording by its logical position rather than by its wording.

I also keep the script text inside the manifest. That gives reviewers a convenient way to compare the intended sentence with the generated audio.

For larger projects, additional fields can record generation dates, file checksums, review status, and revision notes. These fields should describe actual workflow events rather than assumptions.

## 4. Record How the Audio Was Generated

A filename identifies an asset, but it cannot explain how that asset was produced.

I keep voice-selection information in the manifest or a separate generation record.

For example:

```
{
  "voice_id": "narratorA",
  "tool": "VoxClone",
  "source": "web666.cc",
  "output_format": "mp3",
  "generation_status": "completed"
}```

VoxClone, available at web666.cc, is a browser-based text-to-speech tool. Users choose a voice from its voice library, enter text, and export the generated narration as an MP3 file.

It is important to understand the boundary of this workflow: VoxClone does not provide subtitle generation, automatic translation, or video editing. Those responsibilities belong to other tools in the production pipeline.

I use the generation record to document the selected voice and output format, not to pretend that every audio file can be regenerated automatically from repository metadata.

When a voice choice changes, the change should be documented explicitly.

## 5. Handle Script Revisions Without Breaking Existing Assets

Script revisions are where poorly organized repositories become difficult to maintain.

Suppose a sentence changes from:

```
The application is ready for deployment.```

to:

```
The application is ready for its next deployment.```

The corresponding segment identifier remains 002, but its audio must be reviewed and potentially regenerated.

I follow three rules:

1. Keep the segment identifier stable when the logical script segment remains the same.

2. Increase the audio version when a replacement recording is generated.

3. Update the manifest so that it points to the currently approved file.

Do not silently overwrite an approved recording. Keeping the previous version available makes reviews and rollbacks easier.

If a script line is removed, mark the segment as retired or remove its reference from the active manifest. Do not leave an obsolete recording looking like an active release asset.

## 6. Run Release Checks Before Shipping

A successful text-to-speech operation does not guarantee a usable episode.

I run checks at three levels: repository integrity, audio quality, and editorial consistency.

### Repository integrity

Confirm that every manifest entry points to an existing file. Check for duplicate segment identifiers, missing files, and unexpected filenames.

### Audio quality

Listen to the actual MP3 files rather than assuming that successful export means acceptable playback.

Check for:

- Missing words or incomplete sentences.

- Unnatural pauses and pronunciation problems.

- Abrupt beginnings or endings.

- Unexpected silence or clipping.

- Incorrect voice selection.

### Editorial consistency

Compare the narration against the approved script. Confirm that the episode uses the intended language, voice, and revision.

The release checklist is deliberately simple:

- Every active script segment has a manifest entry.

- Every referenced audio file exists.

- Segment identifiers are unique.

- Filenames follow the repository naming convention.

- Approved files use the expected MP3 format.

- Narration matches the approved script.

- Voice selection is consistent with the episode specification.

- No working or rejected recordings are included in the release folder.

- The release manifest points to the approved versions.

A short automated validation script can handle file existence, naming conventions, and duplicate identifiers. Human listening is still necessary for pronunciation, pacing, and overall quality.

## 7. Make Handoff Independent of the Original Creator

A repository is ready for handoff when someone unfamiliar with the production process can answer four questions:

- Which script is authoritative?

- Which audio file belongs to each segment?

- Which recordings are approved?

- What needs to be regenerated when the script changes?

The README should explain the directory structure, filename convention, manifest fields, and release procedure. The manifest should remain the source of truth for script-to-audio mapping.

I also recommend keeping a short change log for each episode. It can record which segments were regenerated, why a voice changed, and which manifest revision was released.

## Final Thoughts

Generated narration should be managed like any other production asset. Separate working files from approved files, give every segment a stable identifier, and use a manifest to connect scripts with their audio.

The most useful test is not whether the original creator can find the correct MP3. It is whether the next person can find it without asking the original creator anything.

That is when the repository has become a workflow rather than a collection of exported audio files.