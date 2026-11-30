# Attribution

`SKILL.md` in this directory is an unmodified copy of the official Frank skill.

- Project: Frank
- Upstream: https://github.com/HimanshuJ16/frank
- License: MIT
- Copyright: Copyright (c) 2026 Frank contributors
- Commit: `44eae7e658497f891d62537dbefa5c7510f861e9`

Source path: `skills/frank/SKILL.md` (the only file in that upstream directory).

The Cursor adapter `.cursor/rules/frank.mdc` is an unmodified copy of upstream `.cursor/rules/frank.mdc` from the same commit. Its front matter sets `alwaysApply: true`. Frank documents Cursor as the rules tier: always-on rules, no receipts gate.

Not copied: the other host adapters, `hooks/`, `scripts/`, and the sibling command skills `frank-help`, `frank-review`, `frank-stats`, and `frank-verify`. Those commands call a local Node plugin via `CLAUDE_PLUGIN_ROOT` and are not required for this skill file. The Modes section inside `SKILL.md` still names `scripts/mode.js`; that script is not installed here, so mode switching does not run.

The MIT license requires the copyright and permission notice to travel with the copy. Full text at this commit: https://github.com/HimanshuJ16/frank/blob/44eae7e658497f891d62537dbefa5c7510f861e9/LICENSE

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
