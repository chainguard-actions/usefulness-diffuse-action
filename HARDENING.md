<!-- markdownlint-disable -->

# Hardening Report: usefulness--diffuse-action/v0.11.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **usefulness--diffuse-action/v0.11.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index bd5c239..774531c 100644
--- a/action.yml
+++ b/action.yml
@@ -25,7 +25,6 @@ inputs:
     description: 'if true, shows additional debug information'
     required: false
     default: 'false'
-
 outputs:
   diff-raw:
     description: "Diffuse full output"
@@ -45,7 +44,6 @@ outputs:
   diff-gh-comment-no-dex-all-collapsed:
     description: "Diffuse full output as Github comment all collapsed, without dex section, workaround for https://github.com/JakeWharton/diffuse/issues/96"
     value: ${{ steps.run-diffuse.outputs.diff-gh-comment-no-dex-all-collapsed }}
-
   summary:
     description: "Diffuse summary"
     value: ${{ steps.run-diffuse.outputs.summary }}
@@ -67,7 +65,6 @@ outputs:
   classes:
     description: "Diffuse classes info"
     value: ${{ steps.run-diffuse.outputs.classes }}
-
   size-old-bytes:
     description: "Old artifact size, number, in Bytes"
     value: ${{ steps.run-diffuse.outputs.size-old-bytes }}
@@ -89,6 +86,23 @@ branding:
 runs:
   using: 'composite'
   steps:
     - id: run-diffuse
       env:
         INPUT_OLD_FILE: ${{ inputs.old-file-path }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I checked the earlier patch against the current action.yml. The one step (run-diffuse) already does what that patch was for: every input and github.token is passed through env:, and the run: script only uses quoted shell variables like "$GITHUB_ACTION_PATH", with no inline ${{ }} expressions. The earlier diff was cut off after its first few lines, so I couldn't see the rest of its 17 added lines. Nothing in the current code needed them. The rest of that patch only removed three blank lines in inputs/outputs, and I removed them again so the file matches. I also read entrypoint.py. It writes its outputs with a random UUID delimiter in the multi-line format, which is safe. It runs diffuse with an argument list rather than through a shell. It downloads diffuse from the repo and version given in the user's inputs, not from the mirror's own ref. I made no other changes.

