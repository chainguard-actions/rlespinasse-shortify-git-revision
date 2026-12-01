<!-- markdownlint-disable -->

# Hardening Report: rlespinasse--shortify-git-revision/v1.6.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rlespinasse--shortify-git-revision/v1.6.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

shortify.sh (run by the composite step in action.yml) writes values that come from workflow inputs straight to $GITHUB_OUTPUT and $GITHUB_ENV. The values are REVISION (from inputs.revision or an inherited env var), SHORT_VALUE, NAME (from inputs.name) and PREFIX (from inputs.prefix). Nothing strips newlines first, i.e. there is no printf '%s' ... | tr -d '\n\r'. The lines are: echo "revision=${REVISION}" >> "$GITHUB_OUTPUT", echo "short=${SHORT_VALUE}" >> "$GITHUB_OUTPUT", and echo "${PREFIX}${NAME}=${REVISION}" / echo "${PREFIX}${NAME}_SHORT=${SHORT_VALUE}" >> "$GITHUB_ENV". When short-on-error is true, a revision containing newlines reaches these writes, so an attacker could add extra environment variables or outputs. The same applies to a name or prefix containing newlines.

Locations:

- `shortify.sh:51`
- `shortify.sh:52`
- `shortify.sh:59`
- `shortify.sh:60`
- `action.yml:46`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed shortify.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/shortify.sh b/shortify.sh
index 8daf1e9..2958ffa 100755
--- a/shortify.sh
+++ b/shortify.sh
@@ -45,18 +45,23 @@ elif [ "${INPUT_CONTINUE_ON_ERROR}" == "false" ]; then
 fi
 
 if [ "${SHORT_PUBLICATION}" == "true" ]; then
+  SAFE_REVISION=$(printf '%s' "${REVISION}" | tr -d '\n\r')
+  SAFE_SHORT_VALUE=$(printf '%s' "${SHORT_VALUE}" | tr -d '\n\r')
+  SAFE_PREFIX=$(printf '%s' "${PREFIX}" | tr -d '\n\r')
+  SAFE_NAME=$(printf '%s' "${NAME}" | tr -d '\n\r')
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

I put the previous harden's sanitizing back into shortify.sh. REVISION, SHORT_VALUE, PREFIX and NAME now go through printf '%s' ... | tr -d '\n\r' first, and only those cleaned copies are written to $GITHUB_OUTPUT, $GITHUB_ENV and the old ::set-output fallback. A newline in an input can no longer add extra outputs or environment variables. The script doesn't use set -e, so running these through a pipe doesn't change how failures are handled. In action.yml I also put the script path in double quotes ("$GITHUB_ACTION_PATH/shortify.sh") so a path containing spaces can't break it; the step's shell is bash, so that is safe there. Nothing was run or tested in this pass.

