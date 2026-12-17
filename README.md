# zed-regex-linter-lsp

This is a language server that acts as a (real-time) "linter" for the Zed editor, where you can configure your own linters with just a few JSON options. Matches are (obviously) handled via regex and will be reported back to the editor as inline diagnostics.

There's currently **one** whole default linter: `annotations`, which is for reporting comments like `// TODO` and `# FIXME`. It's disabled by default though.

## Installation

You can simply install it directly via Zed > `Extensions` > `Regex Linter LSP`.

## Config

```jsonc
{
	"lsp": {
		"regex-linter": {
			"settings": {
				// The key will be used as the LSP's "source", which is the name you see on diagnostics
				"my-cool-linter": {
					// **All** settings are technically optional, but it won't do much without any regex patterns
					// Default is `true` of course, except for built-in linters (see further below)
					"enabled": false,

					// For only matching within comments, which is based off a hardcoded list of comment markers for every language we support
					// Note that this is a pretty dumb match, it won't detect multiline comments if the first line has different syntax than the others (like `/*` and `*`)
					// The only thing we look for is any ASCII whitespace preceding the marker (or the start of the line), so common markers like `//` at least won't trigger on URLs
					// The default is `true` regardless
					"comments_only": false,

					// Only apply to these languages, based on Zed's language names (default is all languages the extension knows about, i.e. what's in `extension.toml`)
					// You can also use Zed's own `language_servers` setting in `settings.json` to exclude us from some languages and prevent even spawning an executable
					"languages": ["Rust"],

					// The default for all of these is just an empty list (obviously)
					// Note that the regexes are case-**sensitive**, but you can make something case-insensitive by using the `(?i)` flag in a separate group
					// Also, you should prolly avoid using named capture groups because they might conflict with our own (you can't really do anything with them anyway)
					"error": ["MY_?ERROR", "((?i)MY_CRITICAL)"],
					"warning": ["MY_?WARNING"],
					"info": ["MY_?INFO"],
				},

				"another-cool-linter": {
					// Same options
				},

				// If you wanna enable built-in linters then you only have to enable them, but you can also extend their default configs here by using the same options as above
				// Note that the simple boolean toggles and `languages` will always be overridden by your own config, but the regex lists will be **merged**
				"annotations": {
					"enabled": true,
				},
			},
		},
	},
}
```

For every given linter it'll only report 1 issue per severity level per line, so e.g. `// MY_ERROR MY_CRITICAL MY_INFO` will only trigger diagnostics for `MY_ERROR` and `MY_INFO`.

The comment matcher is somewhat aware of block comments, but this doesn't span across multiple lines because the LSP still only deals with individual lines. Nested comments can prevent correctly extracting the actual message part, since it only cares about the first comment on the line. This is just a general-purpose "linter", anything that's truly aware of any language's syntax would need a separate, full-fledged LSP anyway. It does support parsing some "label delimiters" (`:` or any amount of `-`) so you can do things like `// TODO: foo` or `# FIXME -- bar` and it'll try to extract the actual message part from that.

## Development setup

If you want to build the **extension** manually then **you'll need support for the `wasm32-wasip2` Rust target**. This is not necessary for the LSP server itself.

There are some [Cargo aliases](./.cargo/config.toml) to simplify linting and building, but they **must be run from the root** of the repo. Tab completion is also supported for such aliases, but note that your shell might have cached previous completions if you ran `cargo` before `cd`'ing to the repo root. For (at least) Bash you can run `complete -r cargo` to clear the cache, and other shells should have similar commands.

You may wanna use release builds for better optimisations (`cargo zrl-srv-build-release` and `cargo zrl-ext-build-release`). Then in your Zed settings, set the path to the local LSP binary as needed:

```jsonc
{
	"lsp": {
		"regex-linter": {
			"binary": {
				//"path": "/some/path/to/repo/root/lsp-server/target/debug/regex-linter-lsp-server",
				"path": "/some/path/to/repo/root/lsp-server/target/release/regex-linter-lsp-server",
			},
			"settings": {
				// ...
			},
		},
	},
}
```

### Adding a new language

1. `extension.toml`: update the `languages` array to include the new language
2. `lsp-server/src/linter/mod.rs`: add corresponding entries to the `LANGUAGE_ID_MAP` and `COMMENT_MARKER_MAP` constants

### Adding a new default linter

1. Copy one of the existing linters inside `lsp-server/src/linter` and rename it to something descriptive
2. Change the `SOURCE` and config as necessary, but note that `enabled` should **always** default to `false`
3. `lsp-server/src/linter/mod.rs`: declare the new module at the very top of the file, and update the first few lines of `parsem_config()` to include a new line with `configs.insert()`
