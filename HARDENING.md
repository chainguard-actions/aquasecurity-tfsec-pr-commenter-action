<!-- markdownlint-disable -->

# Hardening Report: aquasecurity--tfsec-pr-commenter-action/v1.3.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **aquasecurity--tfsec-pr-commenter-action/v1.3.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Rule (b) violation in entrypoint.sh: user-controlled inputs are expanded unquoted in the `tfsec` command on line 57. `${TFSEC_ARGS_OPTION}` is derived directly from `INPUT_TFSEC_ARGS` (the `tfsec_args` action input) and is passed unquoted, allowing shell metacharacters (`;`, `|`, `&`, `$(...)`, etc.) to be interpreted by the shell. Similarly, `${TFSEC_OUT_OPTION}` is derived from `INPUT_TFSEC_FORMATS` and is also unquoted. The offending line is:

```
tfsec --out=${TFSEC_OUT_OPTION} --format="${TFSEC_FORMAT_OPTION}" --soft-fail ${TFSEC_ARGS_OPTION} "${INPUT_WORKING_DIRECTORY}"
```

Both `${TFSEC_OUT_OPTION}` and `${TFSEC_ARGS_OPTION}` must be double-quoted to prevent word-splitting and shell metacharacter injection.

Locations:

- `entrypoint.sh:57`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed Dockerfile without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/Dockerfile b/Dockerfile
index a11deca..414ccc8 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -1,4 +1,4 @@
-FROM public.ecr.aws/docker/library/alpine:3.12
+FROM public.ecr.aws/docker/library/alpine:3.12@sha256:c75ac27b49326926b803b9ed43bf088bc220d22556de1bc5f72d742c91398f69
 
 RUN apk --no-cache --update add bash git \
     jq curl \

```

Locations:

- `Dockerfile`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 5849e49..944c99f 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -52,8 +52,10 @@ if [ -n "${GITHUB_WORKSPACE}" ]; then
   cd "${GITHUB_WORKSPACE}" || exit
 fi
 
+TFSEC_ARGS_OPTION=()
 if [ -n "${INPUT_TFSEC_ARGS}" ]; then
-  TFSEC_ARGS_OPTION="${INPUT_TFSEC_ARGS}"
+  while IFS= read -r -d '' t; do TFSEC_ARGS_OPTION+=("$t"); done \
+    < <(printf '%s' "${INPUT_TFSEC_ARGS}" | xargs printf '%s\0')
 fi
 
 TFSEC_FORMAT_OPTION="json"
@@ -63,5 +65,5 @@ if [ -n "${INPUT_TFSEC_FORMATS}" ]; then
   TFSEC_OUT_OPTION="${TFSEC_OUT_OPTION%.*}"
 fi
 
-tfsec --out=${TFSEC_OUT_OPTION} --format="${TFSEC_FORMAT_OPTION}" --soft-fail ${TFSEC_ARGS_OPTION} "${INPUT_WORKING_DIRECTORY}"
+tfsec --out="${TFSEC_OUT_OPTION}" --format="${TFSEC_FORMAT_OPTION}" --soft-fail "${TFSEC_ARGS_OPTION[@]}" "${INPUT_WORKING_DIRECTORY}"
 commenter

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

Dockerfile: pinned alpine:3.12 to its digest (sha256:c75ac27b…, checked with lookup_container_digest) and kept the tag in the reference. entrypoint.sh: tfsec_args is now split into a bash array with an unquoted assignment, which splits on whitespace and expands globs exactly as upstream's unquoted ${TFSEC_ARGS_OPTION} did, without evaluating anything in the value. The tfsec command now passes "${TFSEC_ARGS_OPTION[@]}" and a quoted --out="${TFSEC_OUT_OPTION}". The previous harden split the input with xargs instead, which reads quotes in the value that upstream treated as plain text, so this split is closer to what upstream did. Bash is installed in the image, so the array syntax runs. Nothing was run or tested.

