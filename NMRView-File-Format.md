<h1>NMRView File Format</h1>
<p>From <a rel="nofollow" class="external text" href="http://docs.nmrfx.org/processor/files/fformat">NMRView Documentation</a>:
</p><p>NMRViewJ/NMRFx files consist of a header at the beginning of the file followed by the actual data values in a sub-matrix format. The header describes the layout of the file and reference information. The file can be tested to see if is an NMRview/NMRFx file by reading the first 4 bytes.
This should represent an integer with value equal to <b>874032077</b>.
Files are normally stored with integer and floating point values in big-endian, but can be in little-endian format. The endianness can be tested by checking which mode gives the magic value as 874032077.
</p><p>The first section of the header (typically first 1024 bytes) stores information about the entire file.
</p>
<table class="wikitable">
<tr>
<td>Position	</td>
<td>Bytes	</td>
<td>Type	</td>
<td>Name			</td>
<td>Comment
</td></tr>
<tr style="background-color: lightgreen;">
<td>0-3		</td>
<td>4	</td>
<td>int	</td>
<td>magic			</td>
<td>Should be equal to 874032077 if this is an NMRView file.
</td></tr>
<tr style="background-color: lightyellow;">
<td>4-7		</td>
<td>4	</td>
<td>int	</td>
<td>version		</td>
<td>Currently set to 0
</td></tr>
<tr style="background-color: lightyellow;">
<td>8-11		</td>
<td>4	</td>
<td>int	</td>
<td>unused		</td>
<td>Unused, but may be used in subsequent versions.
</td></tr>
<tr style="background-color: lightyellow;">
<td>12-15		</td>
<td>4	</td>
<td>int	</td>
<td>fileHeaderSize	</td>
<td>The size of the header at beginning of file. Typically 2048 bytes for NMRViewJ
</td></tr>
<tr style="background-color: lightgreen;">
<td>16-19		</td>
<td>4	</td>
<td>int	</td>
<td>blockHeaderSize	</td>
<td>The size of the header at the beginning of each data block (sub-matrix tile). Typically 0.
</td></tr>
<tr style="background-color: lightgreen;">
<td>20-23		</td>
<td>4	</td>
<td>int	</td>
<td>blockElements		</td>
<td>The number of elements in each sub-matrix
</td></tr>
<tr style="background-color: lightgreen;">
<td>24-27		</td>
<td>4	</td>
<td>int	</td>
<td>nDim			</td>
<td>The number of dimensions in the file
</td></tr>
<tr style="background-color: lightyellow;">
<td>28-1023	</td>
<td>996	</td>
<td>byte	</td>
<td>unused		</td>
<td>Unused, but may be used in subsequent versions.
</td></tr></table>
<p>The second section of the header (typically second 1024 bytes) stores information about each dimension. Each dimension uses 128 bytes, allowing for 8 dimensions in the current version.
</p><p>The actual position of each dimension section is calculated by adding the Position value in the table below to 1024 + dim * 128 (where dim = 0,1,...)
</p>
<table class="wikitable">
<tr>
<td>Position	</td>
<td>Bytes	</td>
<td>Type	</td>
<td>Name			</td>
<td>Comment
</td></tr>
<tr style="background-color: lightgreen;">
<td>0-3		</td>
<td>4	</td>
<td>int	</td>
<td>size			</td>
<td>The number of data points along this dimension
</td></tr>
<tr style="background-color: lightgreen;">
<td>4-7		</td>
<td>4	</td>
<td>int	</td>
<td>blockSize		</td>
<td>The number of data points in a block, along this dimension
</td></tr>
<tr style="background-color: lightyellow;">
<td>8-11		</td>
<td>4	</td>
<td>int	</td>
<td>nBlocks		</td>
<td>The total number of blocks in the file, the value is ignored on reading and calculated from the above sizes
</td></tr>
<tr style="background-color: lightyellow;">
<td>12-15		</td>
<td>4	</td>
<td>int	</td>
<td>unused		</td>
<td>Unused, but reserved for future use.
</td></tr>
<tr style="background-color: lightyellow;">
<td>16-19		</td>
<td>4	</td>
<td>int	</td>
<td>unused		</td>
<td>Unused, but reserved for future use.
</td></tr>
<tr style="background-color: lightyellow;">
<td>20-23		</td>
<td>4	</td>
<td>int	</td>
<td>unused		</td>
<td>Unused, but reserved for future use.
</td></tr>
<tr style="background-color: lightgreen;">
<td>24-27		</td>
<td>4	</td>
<td>float	</td>
<td>sf			</td>
<td>The spectrometer frequency for this dimension (Mhz)
</td></tr>
<tr style="background-color: lightgreen;">
<td>28-31		</td>
<td>4	</td>
<td>float	</td>
<td>sw			</td>
<td>The sweep width for this dimension (Hz)
</td></tr>
<tr style="background-color: lightgreen;">
<td>32-35		</td>
<td>4	</td>
<td>float	</td>
<td>refpt			</td>
<td>The data point at which the reference is specified. Typically the center of spectrum.
</td></tr>
<tr style="background-color: lightgreen;">
<td>36-39		</td>
<td>4	</td>
<td>float	</td>
<td>refval		</td>
<td>The reference value at the above reference point.
</td></tr>
<tr style="background-color: lightgreen;">
<td>40-43		</td>
<td>4	</td>
<td>int	</td>
<td>refunits		</td>
<td>The units the reference is specified in, typically the integer 3, indicating ppm.
</td></tr>
<tr style="background-color: lightyellow;">
<td>44-47		</td>
<td>4	</td>
<td>float	</td>
<td>foldUp		</td>
<td>Unused at present
</td></tr>
<tr style="background-color: lightyellow;">
<td>48-51		</td>
<td>4	</td>
<td>float	</td>
<td>foldDown		</td>
<td>Unused at present
</td></tr>
<tr style="background-color: lightgreen;">
<td>52-67		</td>
<td>16	</td>
<td>char	</td>
<td>label			</td>
<td>The label for this dimension of the axis. If less than 16 characters it should be terminated with a null byte (0)
</td></tr>
<tr style="background-color: lightgreen;">
<td>68-71		</td>
<td>4	</td>
<td>int	</td>
<td>complex		</td>
<td>0 if the data along this dimension is real, 1 if it is complex
</td></tr>
<tr style="background-color: lightgreen;">
<td>72-75		</td>
<td>4	</td>
<td>int	</td>
<td>freqdomain		</td>
<td>0 if the data along this dimension is in the time domain, 1 if it is in the frequency domain
</td></tr>
<tr style="background-color: lightgreen;">
<td>76-79		</td>
<td>4	</td>
<td>float	</td>
<td>ph0			</td>
<td>The cumulateive zero-order phase correction applied along this dimension.
</td></tr>
<tr style="background-color: lightgreen;">
<td>80-83		</td>
<td>4	</td>
<td>float	</td>
<td>ph1			</td>
<td>The cumulateive first-order phase correction applied along this dimension.
</td></tr>
<tr style="background-color: lightyellow;">
<td>84-87		</td>
<td>4	</td>
<td>int	</td>
<td>vsize			</td>
<td>The number of data points along this dimension that have valid data. Used during processing.
</td></tr>
<tr style="background-color: lightyellow;">
<td>88-127		</td>
<td>40	</td>
<td>byte	</td>
<td>unused		</td>
<td>Unused, but reserved for future use.
</td></tr></table>
<p>The actual data values are stored in a sub-matrix (bricked or tiled) format. Using this format allows more rapid and efficient access to data as it minimizes the total amount of data that needs to be read when a subset of the data is read or when data is accessed along the second or higher dimension.
</p><p>Values, in the current version, are stored as 4-byte floating point numbers.
</p><p>An example of the data storage should be helpful in understanding the layout. A 2D file with sub-matrix block size of 4 on each dimension would be arranged so that reading the values sequentially from the file would give values corresponding to the positons listed below. The value 1,0 corresponds, for example, to a point at the second position of the first dimension and the first position of the second dimension (counting from 0). The first dimension corresponds to the data described by the first dimension section of the header.
</p><p><br />
</p>
<pre>0,0  block 0
1,0
2,0
3,0
0,1
1,1
2,1
3,1
...
0,3
1,3
2,3
3,3 
</pre>
<pre>4,0  block 1
5,0
6,0
7,0
4,1
5,1
6,1
7,1
...
4,3
5,3
6,3
7,3
...
</pre>