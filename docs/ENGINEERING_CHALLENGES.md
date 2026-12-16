# Engineering Challenges

## 1. Showing an effect in the browser

**Problem:** an unlock effect is hard to explain with text.

**Approach:** the page includes a phone frame that plays the effect.

**Trade-off:** the web preview has to be kept in step with the app.

**Outcome:** visitors see the product before installing.

## 2. One code base for app and site

**Problem:** app and website share brand, copy and effects.

**Approach:** both are built from the same React project.

**Trade-off:** the project has to support two build targets.

**Outcome:** changes to effects and translations carry across.

## 3. A form that resists spam

**Problem:** open contact forms attract bots.

**Approach:** a small sum puzzle and server-side handling sit in front of submissions.

**Trade-off:** a lightweight check, not a strong barrier.

**Outcome:** less noise without third-party captchas.
