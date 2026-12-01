<!-- markdownlint-disable -->

# Hardening Report: rlespinasse--shortify-git-revision/v1.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rlespinasse--shortify-git-revision/v1.6.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

shortify.sh (the script run by the composite step in action.yml) writes values that come from workflow inputs to the special environment files without first running printf '%s' ... | tr -d '\n\r' on them. REVISION comes from inputs.revision or from an inherited env var named by inputs.name. When short-on-error=true it can skip git validation, and it is then written as `echo "revision=${REVISION}" >> "$GITHUB_OUTPUT"`. SHORT_VALUE is written the same way. NAME and PREFIX (from inputs.name and inputs.prefix) and REVISION are written as `echo "${PREFIX}${NAME}=${REVISION}"` and `echo "${PREFIX}${NAME}_SHORT=${SHORT_VALUE}"` into a block that is appended to "$GITHUB_ENV". A value containing a newline can inject arbitrary output or environment entries, for example LD_PRELOAD or BASH_ENV.

Locations:

- `shortify.sh:49`
- `shortify.sh:50`
- `shortify.sh:58`
- `shortify.sh:59`
- `shortify.sh:60`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed shortify.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/shortify.sh b/shortify.sh
index 8daf1e9..6741391 100755
--- a/shortify.sh
+++ b/shortify.sh
@@ -33,7 +33,7 @@ if [ "$(git cat-file -e "${REVISION}" 2>&1)" == "" ]; then
   SHORT_PUBLICATION="true"
 elif [ "${INPUT_SHORT_ON_ERROR}" == "true" ]; then
   if [ -n "${INPUT_LENGTH}" ]; then
-    SHORT_VALUE=$(cut -c1-"${INPUT_LENGTH}" <<<"${REVISION}")
+    SHORT_VALUE=$(cut -c1-"${INPUT_LENGTH}" <<< "${REVISION}")
     SHORT_PUBLICATION="true"
   else
     echo "::error ::The input 'length' is mandatory with 'short-on-error' set to 'true'"
@@ -45,18 +45,23 @@ elif [ "${INPUT_CONTINUE_ON_ERROR}" == "false" ]; then
 fi
 
 if [ "${SHORT_PUBLICATION}" == "true" ]; then
+  SAFE_REVISION=$(printf '%s' "${REVISION}" | tr -d '\n\r')
+  SAFE_SHORT_VALUE=$(printf '%s' "${SHORT_VALUE}" | tr -d '\n\r')
+
   if [ -f "$GITHUB_OUTPUT" ]; then
-    echo "revision=${REVISION}" >> "$GITHUB_OUTPUT"
-    echo "short=${SHORT_VALUE}" >> "$GITHUB_OUTPUT"
+    echo "revision=${SAFE_REVISION}" >> "$GITHUB_OUTPUT"
+    echo "short=${SAFE_SHORT_VALUE}" >> "$GITHUB_OUTPUT"
   else
-    echo "::set-output name=revision::${REVISION}"
-    echo "::set-output name=short::${SHORT_VALUE}"
+    echo "::set-output name=revision::${SAFE_REVISION}"
+    echo "::set-output name=short::${SAFE_SHORT_VALUE}"
   fi
 
   if [ "${INPUT_PUBLISH_ENV}" == "true" ]; then
+    SAFE_PREFIX=$(printf '%s' "${PREFIX}" | tr -d '\n\r')
+    SAFE_NAME=$(printf '%s' "${NAME}" | tr -d '\n\r')
     {
-      echo "${PREFIX}${NAME}=${REVISION}"
-      echo "${PREFIX}${NAME}_SHORT=${SHORT_VALUE}"
+      echo "${SAFE_PREFIX}${SAFE_NAME}=${SAFE_REVISION}"
+      echo "${SAFE_PREFIX}${SAFE_NAME}_SHORT=${SAFE_SHORT_VALUE}"
     } >>"$GITHUB_ENV"
   fi
 fi

```

Locations:

- `shortify.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

In shortify.sh, REVISION, SHORT_VALUE, PREFIX and NAME now go through printf '%s' | tr -d '\n\r' before they are written to GITHUB_OUTPUT and GITHUB_ENV (and to the old ::set-output fallback), so a newline in an input can no longer add extra output or environment entries. This puts back the previous harden's security change. I left out its other edit, adding a space in `<<<"${REVISION}"`, because it only changes formatting. Nothing was run to test this. Capturing a value through a pipe doesn't lose any errors here: the script has no `set -e`, and the only commands that could fail run before these lines. I didn't need to change action.yml, since all inputs already reach the script through env:.

