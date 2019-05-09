<img align="right" src="https://github.com/gryk/CONNJUR_spike/blob/master/images/procparPanel.png" width = "240"> The **Procpar Panel** is a GTK widget for displaying, searching and scrolling through parameters stored in a Varian procpar file. The panel layout requires 4 basic components.  A **GTK treestore**; a **GTK treeview** named procparTreeView; two **GTK Treeview Columns** for parameters and values; and a **GTK search entry bar** named procparSearchEntry.
<P>The Varian procpar file must be parsed into either a GTK liststore or treestore.  The GTK treeview can display either type.  The model for the treeview is then assigned to the treestore, searching is enabled, and finally the search entry bar is connected to the view. <P> Example code is shown below:

```C
procparView = GTK_TREE_VIEW(gtk_builder_get_object(builder,"procparTreeView"));
procparStore = parseProcpar(filename);
gtk_tree_view_set_model(procparView,GTK_TREE_MODEL(procparStore));
gtk_tree_view_set_enable_search(procparView,TRUE);
gtk_tree_view_set_search_entry(procparView,GTK_ENTRY(gtk_builder_get_object(builder,"procparSearchEntry")));
```

Code for this widget is found at: https://github.com/gryk/CONNJUR_spike/tree/master/cjrShowProcpar