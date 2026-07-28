<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration Overview</h1><p><strong>Language:</strong> English | [[Configuration-ZH|简体中文]]</p><p>SuperbAddon uses JSON configuration files and data-driven rule files. All user-editable configuration is stored under:</p><pre><code class="language-text">config/superbaddon/
</code></pre><p>The files are created automatically when the game or server starts. Shell Ejection scan output is created when the scan command is executed.</p><hr><h2>Configuration Directory</h2><pre><code class="language-text">config/
└── superbaddon/
    ├── content_control.json
    ├── vehicle_recipe_override.json
    ├── mts_compat.json
    └── shell_ejection/
        └── generated_scan/
            └── &lt;namespace&gt;/
                ├── items/
                └── vehicles/
</code></pre><p><code inline="">config/superbaddon/content_control.json</code><br>→ [[Content-Control|Content Control reference]]</p><p><code inline="">config/superbaddon/vehicle_recipe_override.json</code><br>→ [[Vehicle-Recipe-Override|Vehicle Recipe Override reference]]</p><p><code inline="">config/superbaddon/mts_compat.json</code><br>→ [[MTS-Compatibility|MTS Compatibility reference]]</p><p><code inline="">config/superbaddon/shell_ejection/</code><br>→ [[Shell-Ejection|Shell Ejection reference]]</p><hr><h2>Which Configuration Should I Use?</h2>
Goal | Configuration
-- | --
Remove recipes for an item, block, or vehicle | content_control.json
Prevent selected content from loading where supported | content_control.json
Disable SuperbWarfare ore generation | content_control.json
Change a vehicle's assembling materials | vehicle_recipe_override.json
Change a vehicle's assembling-table category | vehicle_recipe_override.json
Disable an individual vehicle assembling recipe | vehicle_recipe_override.json
Configure MTS jerrycans, fuel pumps, or fuel conversion | mts_compat.json
Configure the optional MTS control bridge | mts_compat.json
Add or change shell ejection behavior | Files under shell_ejection/
Restrict ammunition accepted by a gun or vehicle weapon | Files under shell_ejection/
Select different casings for different ammunition | Files under shell_ejection/

<p>SuperbAddon commands require permission level <code inline="">2</code>.</p><p>A full restart is the safest option after changing several configuration systems at the same time.</p><hr><h2>JSON Rules</h2><p>All SuperbAddon configuration files use standard JSON.</p><ul><li><p>Use double quotation marks around keys and string values.</p></li><li><p>Do not add comments such as <code inline="">// comment</code>.</p></li><li><p>Do not leave a trailing comma after the final entry.</p></li><li><p>Use complete registry IDs such as <code inline="">superbwarfare:ah_6</code>.</p></li><li><p>Keep IDs lowercase.</p></li><li><p>Back up working configurations before running a new Shell Ejection scan.</p></li></ul><p>Example of a valid registry ID:</p><pre><code class="language-json">"superbwarfare:ah_6"
</code></pre><p>Invalid examples:</p><pre><code class="language-text">AH-6
ah_6
superbwarfare/ah_6
</code></pre><p>The namespace is required because SuperbAddon can also process compatible content provided by other namespaces.</p><hr><h2>Recommended Modpack Workflow</h2><ol><li><p>Start the game or server once to generate the default files.</p></li><li><p>Configure <code inline="">content_control.json</code> first.</p></li><li><p>Configure <code inline="">vehicle_recipe_override.json</code> for vehicles that remain available.</p></li><li><p>Configure <code inline="">mts_compat.json</code> only when MTS integration is required.</p></li><li><p>Run the Shell Ejection scan.</p></li><li><p>Review and edit the generated Shell Ejection files.</p></li><li><p>Reload or restart.</p></li><li><p>Test recipes, creative tabs, vehicle spawning, ammunition consumption, and casing output.</p></li><li><p>Copy the tested <code inline="">config/superbaddon/</code> directory into the modpack's default configuration.</p></li></ol><p>Do not distribute unreviewed scan output. The scanner discovers candidates; it does not know the intended balance or progression of the modpack.</p></body></html><!--EndFragment-->
</body>
</html>