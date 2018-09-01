<h1>Sparky File Format</h1>
<p>From <a rel="nofollow" class="external text" href="http://www.cgl.ucsf.edu/home/sparky/manual/files.html#UCSFFormat">Sparky Manual</a>:
</p><p>Here is a sketchy description of the UCSF NMR data format as used by Sparky. Sparky needs to know the dimension, data matrix size, data values, nucleus types, and parameters to convert data indices to ppm and Hz. The ppm and Hz scales are determined by knowing along each axis the transmitter frequency, spectral width, and ppm value for index 0. Given this information you can write a UCSF NMR data file for input to Sparky. The file format is somewhat complicated. The data matrix is broken down into small arrays so that small regions of the data can be read with few disk accesses.
</p><p>A UCSF NMR data file is a binary file with a 180 byte header, followed by 128 byte headers for each axis of the spectrum, followed by the spectrum data. All integer and float values in the file have big endian byte order independent of the native byte order for the machine that wrote the file. An int has big endian order if the most significant byte appears first in the file (or at the lowest memory address). Sun Sparc and SGI Rx000 processors are big endian and DEC Alpha and Intel x86 are little endian. If you write a conversion program to produce UCSF format the code should check the native byte order at run time and reverse floats and ints if necessary before writing them out. All float values are in IEEE format. All header bytes not described below should be set to zero.
</p><p>The 180 byte header contains:
</p>
<table class="wikitable">
<tr>
<td>position	</td>
<td>bytes	</td>
<td>contents	              </td>
<td>required value
</td></tr>
<tr>
<td>0-9	        </td>
<td>10	</td>
<td>file type	            = </td>
<td>UCSF NMR (8 character null terminated string)
</td></tr>
<tr>
<td>10	        </td>
<td>1	</td>
<td>dimension of spectrum       </td>
<td>
</td></tr>
<tr>
<td>11	        </td>
<td>1	</td>
<td>number of data components = </td>
<td> 1 (for real data)
</td></tr>
<tr>
<td>13	        </td>
<td>1	</td>
<td>format version number	    = </td>
<td> 2 (for current format)
</td></tr></table>
<p>The first byte in the file is position 0. A complex spectrum has two components. Sparky only reads real data and I will only describe below the layout for real data so set the number of components to 1. Use format version number 2.
</p><p>For each axis of the spectrum write a 128 byte header of the following form:
</p>
<table class="wikitable">
<tr>
<td>position</td>
<td>bytes  </td>
<td>contents
</td></tr>
<tr>
<td>0	  </td>
<td>6	   </td>
<td>nucleus name (1H, 13C, 15N, 31P, ...) null terminated ASCII
</td></tr>
<tr>
<td>8	  </td>
<td>4	   </td>
<td>integer number of data points along this axis
</td></tr>
<tr>
<td>16	  </td>
<td>4  	   </td>
<td>integer tile size along this axis
</td></tr>
<tr>
<td>20	  </td>
<td>4	   </td>
<td>float spectrometer frequency for this nucleus (MHz)
</td></tr>
<tr>
<td>24	  </td>
<td>4	   </td>
<td>float spectral width (Hz)
</td></tr>
<tr>
<td>28	  </td>
<td>4	   </td>
<td>float center of data (ppm)
</td></tr></table>
<p>
</p><p>Next comes the spectrum data floating point values. The full data matrix is divided into tiles. Each tile is written to the file as an array with the highest axis varies fastest. If a tile size does not evenly divide the data matrix size then there will be a partial tiles at the edge. Partial tiles are written out as a full tiles with zero values for the region outside the data matrix. The tiles themselves form an array and are written out in sequence with highest axis varying fastest.
</p><p>Here is a detailed example of how the floating point values are written. Suppose we have a 2D spectrum with matrix that is 1024 by 4096 data points. Each value is a 4 byte IEEE floating point number. So the data takes up 16 MBytes (1024 x 4096 x 4 bytes). Sparky wants to be able to show you a small region of the spectrum without any delay, so the data is stored in small rectangular blocks (tiles). Only the tiles needed to display the region you are viewing need to be read from disk. The size of tiles in UCSF format files is typically 32 Kbytes or 16 Kbytes, although a little bit bigger sizes like 128 Kbytes would be reasonable with current disk drive seek times (circa 1999). The current conversion programs that produce UCSF format divide each axis of the data matrix by 2 in steps until the resulting tile size is less than or equal to 32 Kbytes. For purposes of example I will instead take tiles that are 128 by 256 floating point values. So each one is 128 Kbytes ( = 128 * 256 * 4). Then an 8 = (1024 / 128) by 16 = (4096 / 256) grid of tiles covers the 1024 by 4096 data matrix. Denote a point in the data matrix like (312,1587) and a tile {2,5}. Call the two axes w1 and w2. Tile {0,0} includes a rectangle of data values from 0 to 127 along axis w1, and 0 to 255 along axis w2. Tile {a,b} is the data rectangle a*128 to (a+1)*128 - 1 along axis w1 and b*256 to (b+1)*256 - 1 along axis w2.
</p><p>You write the tiles in the following order.
</p><p>{0,0}
{0,1}
{0,2}
.
.
{0,7}
</p><p>{1,0}
{1,1}
{1,2}
.
.
{1,7}
</p><p>.
.
.
</p><p>{15,0}
{15,1}
{15,2}
.
.
{15,7}
</p><p><b>This order is what was meant above by the phrase "highest axis varies fastest". In this case the w2 axis varies fastest.</b> Each tile is output with the same rule. Tile {0,0} has its 128 by 256 floating point values output in the following order:
</p><p>(0,0)
(0,1)
(0,2)
.
.
(0,255)
</p><p>(1,0)
(1,1)
(1,2)
.
.
(1,255)
</p><p>.
.
.
</p><p>(127,0)
(127,1)
(127,2)
.
.
(127,255)
</p><p>For 3D data the tiles are 3D data cubes. The order of writing the grid of tiles out has the w3 axis varying fastest, w2 second fastest, and w1 slowest. Likewise each tile's cube of floating point values are written out in order having the w3 axis vary fastest, w2 second fastest, and w1 slowest.
</p>
<h2>Sparky Source Code</h2>
<p>This is a more detailed description of the binary header information.  This description stems from an examination of the Sparky Source Code, in particular, the file ucsffile.cc.  The 180 byte header is essentially the NMR_HEADER data structure, while the 128 byte headers are the NMR_AXIS data structure.  Each structure has unused pointers.  Unused is saved in the axis header, the other is not saved to the file header.  However, the file header does include byte padding for alignment of the structure fields by a 32-bit compiler.  (Key: Green refers to metadata which is typically set correctly by Sparky and useful to manage.  Yellow are fields which are either not typically set or are not used by anything.)
</p><p>The 180 byte header contains:
</p>
<table class="wikitable">
<tr>
<td>position	</td>
<td>bytes	</td>
<td>field name            </td>
<td>description	              </td>
<td>purpose / options
</td></tr>
<tr style="background-color: lightgreen;">
<td>0-9	        </td>
<td>10	</td>
<td>ident                 </td>
<td>file type	              </td>
<td>"UCSF NMR" required for version 2 (null terminated ASCII)
</td></tr>
<tr style="background-color: lightgreen;">
<td>10	        </td>
<td>1	</td>
<td>naxis                 </td>
<td>number of dimensions        </td>
<td> Must be 2, 3 or 4
</td></tr>
<tr style="background-color: lightgreen;">
<td>11	        </td>
<td>1	</td>
<td>ncomponents           </td>
<td>number of data components   </td>
<td> Must be 1 (real data, not complex or hypercomplex)
</td></tr>
<tr style="background-color: lightgreen;">
<td>12	        </td>
<td>1	</td>
<td>encoding              </td>
<td>unknown                     </td>
<td> Seems to be always set to false: 0
</td></tr>
<tr style="background-color: lightgreen;">
<td>13	        </td>
<td>1	</td>
<td>version               </td>
<td>format version number	      </td>
<td> Must be 2 (for current format)
</td></tr>
<tr style="background-color: lightgreen;">
<td>14-22	        </td>
<td>9	</td>
<td>owner                 </td>
<td>user name who created file  </td>
<td> whoever executed pipe2ucsf (null terminated ASCII)
</td></tr>
<tr style="background-color: lightgreen;">
<td>23-48	        </td>
<td>26	</td>
<td>date                  </td>
<td>date user created file      </td>
<td> when pipe2ucsf was executed (null terminated ASCII)
</td></tr>
<tr style="background-color: lightyellow;">
<td>49-128	        </td>
<td>80	</td>
<td>comment               </td>
<td>unknown                     </td>
<td> Does not appear to be used (null terminated ASCII)
</td></tr>
<tr style="background-color: lightyellow;">
<td>129-131        </td>
<td>3	</td>
<td>----                  </td>
<td>byte padding                </td>
<td> structure alignment by compiler
</td></tr>
<tr style="background-color: lightyellow;">
<td>132-139        </td>
<td>8	</td>
<td>seek_pos              </td>
<td>type long                   </td>
<td> Does not appear to be used
</td></tr>
<tr style="background-color: lightyellow;">
<td>140-179        </td>
<td>40	</td>
<td>scratch               </td>
<td>unknown                     </td>
<td> Does not appear to be used (null terminated ASCII)
</td></tr></table>
<p>For each axis of the spectrum there is a 128 byte header of the following form:
</p>
<table class="wikitable" style="background-color:lightyellow;">

<tr style="background-color: #eeeeee;">
<td>position</td>
<td>bytes  </td>
<td>bit	</td>
<td>data type		</td>
<td>field name 			</td>
<td>contents
</td></tr>
<tr style="background-color: lightgreen;">
<td>0-5	  </td>
<td>6	  </td>
<td>	</td>
<td>char[]		</td>
<td>nucleus 			</td>
<td>nucleus name (1H, 13C, 15N, 31P, ...) null terminated ASCII
</td></tr>
<tr style="background-color: lightyellow;">
<td>6-7	  </td>
<td>2	  </td>
<td>	</td>
<td>short         	</td>
<td>spectral_shift 		</td>
<td>spectral shift: seems to be left or right circular shift?
</td></tr>
<tr style="background-color: lightgreen;">
<td>8-11	  </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int  	</td>
<td>npoints 			</td>
<td>number of active data points along this axis
</td></tr>
<tr style="background-color: lightgreen;">
<td>12-15	  </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int  	</td>
<td>size 				</td>
<td>total size of axis
</td></tr>
<tr style="background-color: lightgreen;">
<td>16-19	  </td>
<td>4  	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>bsize 			</td>
<td>integer tile size (# of points per cache block)
</td></tr>
<tr style="background-color: lightgreen;">
<td>20-23	  </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>spectrometer_freq 		</td>
<td>spectrometer frequency for this nucleus (MHz)
</td></tr>
<tr style="background-color: lightgreen;">
<td>24-27	  </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>spectral_width 		</td>
<td>spectral width (Hz)
</td></tr>
<tr style="background-color: lightgreen;">
<td>28-31	  </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>xmtr_freq 			</td>
<td>center of data (ppm)
</td></tr>
<tr>
<td>32-35	  </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>zero_order 			</td>
<td>phase correction  (unknown units)
</td></tr>
<tr>
<td>35-39	  </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>first_order 			</td>
<td>phase correction  (unknown units)
</td></tr>
<tr>
<td>40-43	  </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>first_pt_scale		</td>
<td>scaling for first point
</td></tr>
<tr>
<td>44-47	  </td>
<td>4	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>status.transformed 		</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int  	</td>
<td>status.base_corrected		</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>14	</td>
<td>unsigned int  	</td>
<td>status.reserved 		</td>
<td>
</td></tr>
<tr>
<td>48-51	  </td>
<td>4	  </td>
<td>2	</td>
<td>unsigned int		</td>
<td>flags.fid.convolution 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>flags.fid.dc_offset 		</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>flags.fid.forward_extend 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>flags.fid.backward_extend 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>2	</td>
<td>unsigned int		</td>
<td>flags.fid.replace 	 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>4	</td>
<td>unsigned int		</td>
<td>flags.fid.apodization 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>2	</td>
<td>unsigned int		</td>
<td>flags.fid.ft_code 	 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>4	</td>
<td>unsigned int		</td>
<td>flags.fid.nfills 		</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>flags.fid.absolute_value 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>flags.fid.spectrum_reverse 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>1	</td>
<td>unsigned int		</td>
<td>flags.fid.baseline_offset 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>2	</td>
<td>unsigned int		</td>
<td>flags.fid.baseline_fit 	</td>
<td>
</td></tr>
<tr>
<td>	  </td>
<td>	  </td>
<td>10	</td>
<td>unsigned int		</td>
<td>flags.fid.reserved 		</td>
<td>
</td></tr>
<tr>
<td>52-53	  </td>
<td>2	  </td>
<td>	</td>
<td>short			</td>
<td>conv.width			</td>
<td> half width of window
</td></tr>
<tr>
<td>54-55    </td>
<td>2	  </td>
<td>	</td>
<td>short			</td>
<td>conv.extrapolation		</td>
<td> # points at ends to extrapolate
</td></tr>
<tr>
<td>56-59    </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>apo.p1.shift 			</td>
<td> union.  Alt float p2.gaussian
</td></tr>
<tr>
<td>60-63    </td>
<td>4	  </td>
<td>	</td>
<td>float        		</td>
<td>apo.p1.line_broad		</td>
<td> union.  Alt unused
</td></tr>
<tr>
<td>64-67    </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>forward.start			</td>
<td>
</td></tr>
<tr>
<td>68-69    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>forward.poly_order		</td>
<td>
</td></tr>
<tr>
<td>70-71    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>forward.npredicted		</td>
<td>
</td></tr>
<tr>
<td>72-73    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>forward.npoints		</td>
<td>
</td></tr>
<tr>
<td>74-75    </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>backwards.start		</td>
<td>
</td></tr>
<tr>
<td>76-79    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>backwards.poly_order		</td>
<td>
</td></tr>
<tr>
<td>80-81    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>backwards.npredicted		</td>
<td>
</td></tr>
<tr>
<td>82-83    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>backwards.npoints		</td>
<td>
</td></tr>
<tr>
<td>84-87    </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>replace.before_start		</td>
<td>
</td></tr>
<tr>
<td>88-91    </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>replace.after_start		</td>
<td>
</td></tr>
<tr>
<td>92-95    </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>replace.first			</td>
<td>
</td></tr>
<tr>
<td>96-97    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>replace.npredicted		</td>
<td>
</td></tr>
<tr>
<td>98-99    </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>replace.poly_order		</td>
<td>
</td></tr>
<tr>
<td>100-101  </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>replace.before_npoints	</td>
<td>
</td></tr>
<tr>
<td>102-103  </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>replace.after_npoints		</td>
<td>
</td></tr>
<tr>
<td>104-107  </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>base_offset.start		</td>
<td>
</td></tr>
<tr>
<td>108-111  </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>base_offset.end		</td>
<td>
</td></tr>
<tr>
<td>112-115  </td>
<td>4	  </td>
<td>	</td>
<td>unsigned int		</td>
<td>base_fit.solvent_start	</td>
<td>
</td></tr>
<tr>
<td>116-117  </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>base_fit.poly_order		</td>
<td>
</td></tr>
<tr>
<td>118-119  </td>
<td>2	  </td>
<td>	</td>
<td>unsigned short	</td>
<td>base_fit.solvent_width	</td>
<td>
</td></tr>
<tr>
<td>120-123  </td>
<td>4	  </td>
<td>	</td>
<td>void* pointer 	</td>
<td>unused			</td>
<td>
</td></tr>
<tr>
<td>124-127  </td>
<td>4	  </td>
<td>	</td>
<td>----                  </td>
<td>byte padding                  </td>
<td>
</td></tr></table>
<p>Finally, returning to the color coding.  In the source code of Sparky, it is mentioned that the processing parameters for each axis are only included as legacy data from an older processing program called Striker.  In Aug 2018, mgryk converted two nmrPipe files to Sparky format using pipe2ucsf.  Even though the processing parameters were stored in the nmrPipe header, the Sparky header was filled with all 0's.  Thus, it appears that this header data is actually 'superfluous junk'.  In principle, we could have CONNJUR Spectrum Translator convert nmrPipe to Sparky and set this metadata.  However, since Striker is obsolete, such metadata would not be useful for it's intended purpose.  For now, mgryk is in favor of ignoring this metadata completely.
</p>