# Distribution review

**Public project scope is reviewed documentation and selected development screenshots/statistical illustrations only.** No executable, asset archive, installer, binary patch, playable build, source archive or media is approved for distribution. This document records the review decision. It grants no rights.

| Material | Review decision |
| --- | --- |
| New release notes and instructions | Keep the small, explicitly listed text files for owner review. Check authorship, accuracy and the intended documentation license before publication. |
| Engine code, build tools and dependencies | Withhold until provenance, redistribution terms, embedded data and required notices are checked file by file. A repository license cannot establish permission for unrelated inputs. |
| Normal and diagnostic game images | Local use only. Both contain content for which redistribution permission has not been established. |
| Artwork, title treatments, models, textures, animations, maps, game data and derived banks | Exclude original and converted forms. Compression or a different file extension does not resolve the outstanding permissions. |
| Dialogue, effects, score, audio banks, video and screenshots | Exclude. No original game audio, video or source asset pack is included. The project page uses only individually reviewed screenshots of the demake and an original test-results graphic. |
| Development and testing files | Exclude saves, firmware, keys, raw logs, personal information, local paths, diagnostics, temporary files and internal manifests. |

## Possible later distribution paths

1. Review independently authored engine files and redistributable dependencies in a separate clean tree. Keep generated tables and embedded binary data outside that tree until their origins are established.
2. If the necessary permissions and independently reviewed tooling exist, document a local build with user-provided inputs. Verify a clean build without bundling or fetching proprietary content. No such public workflow has been qualified for this beta.
3. Evaluate any proposed patch against its exact inputs and decoded contents. A patch can carry original bytes. No patch is included here.
4. Review the final tree, its history and the extracted release archive separately. Check notices, asset provenance, private strings, checksums and owner approval before creating a tag, changing visibility or attaching a file.

This is an unofficial project. No endorsement or affiliation is implied.

[Release notes](../RELEASE_NOTES.md) · [Test status](TEST_STATUS.md)
