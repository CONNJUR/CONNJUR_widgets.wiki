<img align="right" src="https://github.com/gryk/CONNJUR_spike/blob/master/images/proteinBackbonePanel.png" width = "240"> The **Protein Backbone Panel** is a GTK/cairo widget for highlighting the atoms observed in a given NMR experiment. <P>
The drawing code is broken into four blocks.  
1. Data structures for the backbone atoms are created.  
2.  Coordinates for each atom are calculated keeping the H<sub>N</sub> in the center. 
3. The backbone scaffold is drawn.  
4.  Atoms are drawn on top of scaffold. 
<P>  Coloring of the atoms is customized by passing a data structure for that purpose.  <P>Example code is shown below:

```C
AtomColor myColor = getAtomColors(varianPars.seqfil);
GtkWidget *drawArea;
drawArea = GTK_WIDGET(gtk_builder_get_object(builder,"drawingarea1"));
g_signal_connect (G_OBJECT(drawArea), "draw", G_CALLBACK(backbone_callback), &myColor);
```
Code for this widget is found at: https://github.com/gryk/CONNJUR_spike/tree/master/cjrShowVarian