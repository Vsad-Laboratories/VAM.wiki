<html><head></head><body><h1>CLI Reference</h1><p>VAM provides a command-line interface for direct operations.</p><h2>Current Commands</h2>
Command | Purpose
-- | --
vam | Launch the main interface
vam help | Display help
vam version | Display version information

<h2>Future Command Structure</h2><p>The planned CLI follows a predictable command model:</p><pre><code class="language-text">vam &lt;command&gt; [arguments]
</code></pre><p>Examples of planned operations include:</p><pre><code class="language-text">vam list
vam search &lt;query&gt;
vam info &lt;package&gt;
vam install &lt;package&gt;
vam remove &lt;package&gt;
vam update
vam doctor
</code></pre><blockquote><p>Planned commands are not necessarily implemented yet.</p></blockquote><h2>Design Principles</h2><ul><li><p>Predictable syntax</p></li><li><p>Useful errors</p></li><li><p>Script-friendly behavior</p></li><li><p>Minimal unnecessary output</p></li><li><p>Clear exit behavior</p></li><li><p>No hidden system modifications</p></li></ul></body></html>