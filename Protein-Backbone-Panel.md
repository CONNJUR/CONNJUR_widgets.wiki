<img align="right" src="https://github.com/gryk/CONNJUR_spike/blob/master/images/proteinBackbonePanel.png" width = "240"> The **Protein Backbone Panel** is a GTK/cairo widget for highlighting the atoms observed in a given NMR experiment. <P>
The drawing code is broken into four blocks.  
1. Data structures for the backbone atoms are created.  
2.  Coordinates for each atom are calculated keeping the H<sub>N</sub> in the center. 
3. The backbone scaffold is drawn.  
4.  Atoms are drawn on top of scaffold. <P>  Coloring of the atoms is customized by passing a data structure for that purpose.  Example code is shown below:
