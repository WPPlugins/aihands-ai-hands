=== AI Hands ===
Contributors: aihands
Tags: ai, agents, code editor, admin
Requires at least: 5.5
Tested up to: 7.1
Requires PHP: 7.2
Stable tag: 0.2.1
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Gives AI assistants plain, readable code boxes across WordPress, plus a small machine-readable door they can check without logging in.

== Description ==

WordPress swaps plain code textareas for a syntax-highlighting editor (CodeMirror) that renders itself over the real textarea. AI assistants reading or driving the admin see an invisible textarea under a surface they cannot use, so their edits silently fail. AI Hands turns every code box back into a plain, visible, typeable textarea, for every user, on every admin screen.

It also adds three read-only machine doors:

* /ai-hands/v1/status - JSON status check (plugin version, plain boxes on)
* /ai-hands/v1/guide - plain-text guide of what the plugin fixes and how to verify
* /ai-hands/v1/report - full site health report (WordPress/PHP versions, active plugins, pending updates, limits), signed-in administrators only

The same doors also exist under /wp-json/ai-hands/v1/. Nothing in this plugin writes to the site.

== Installation ==

1. Upload the plugin zip through Plugins > Add Plugin > Upload.
2. Activate. There are no settings.

== Changelog ==

= 0.2.0 =
* Added /ai-hands/v1/guide, a plain-text guide for AI agents.
* Added /ai-hands/v1/report, a full site health report for signed-in admins.
* The three doors also serve at their own bare paths outside /wp-json, so AI bots blocked on the REST API prefix can still read them.

= 0.1.0 =
* First version: plain code boxes site-wide and a public status endpoint.
