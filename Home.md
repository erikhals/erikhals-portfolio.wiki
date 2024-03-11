Welcome to the erikhals-portfolio wiki!
`/* Enter CSS theme tweaks here */

* {
 color: #DDD;
}

.dt_plugin_ui_main,
#blending-box,
#guides-module-combobox
{
  padding: 0.28em 1.2em;
}


.dt_section_label:not(#blending-box),
#blending-box .dt_section_label label, /* we need to separate what we apply on label and not after for those lines as they have icons on it */
#blending-box .dt_section_label .dt_bauhaus  /* same here for drawn mask line */
{
  padding: .48em 0 .14em 0;
  color: @section_label;
  font-family: sans-serif, "Arial Unicode MS";
  font-weight: 500;
  font-size: 0.9em;
  letter-spacing: 0.1rem;
}

/* then spacing around bauhaus widgets */
.dt_bauhaus
{
  margin: 0.36em 0 0.6em 0.36em;
}

/* Default Gtk buttons and other entries */
checkbutton check,
#non-flat
{
  border: none;
  margin: 3px 6px 3px 3px;
  padding: 2px;
  min-width: 1em;
  min-height: 1em;
}`