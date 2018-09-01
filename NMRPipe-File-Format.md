<h1>NMRPipe File Format</h1>
<p>Mostly from fdatap.h
</p><p>The NMRPipe header is 2048 bytes.  It is essentially a 512 element array of 4-byte floats.  However, some of the contiguous floats are actually recast into char's for storing strings.  Integer metadata is simply recorded as floats.  fdatap.h defines named constants to provide a key-value lookup using the array indices.
</p><p>Two notes.  One, the actual data sizes of the file appear to be given by array elements 99, 219, 15 and 32, corresponding to FDSIZE, FDSPECNUM, FDF3SIZE and FDF4SIZE.  Two, the "correct first point" C1 value and the ZF sizes appear to be negated.  (Array elements: 108, 404, 409, 418, 423, 
437, 438 and 439)
</p>
<table class="wikitable">
<tr>
<td>Array Index	</td>
<td>Name			</td>
<td>Comment
</td></tr>
<tr style="background-color: lightgreen;">
<td>0		</td>
<td>FDMAGIC		</td>
<td>Should be zero in valid NMRPipe file
</td></tr>
<tr style="background-color: lightgreen;">
<td>1		</td>
<td>FDFLTFORMAT		</td>
<td>Constant defining floating point format. (IEEE or VAX).
</td></tr>
<tr style="background-color: lightgreen;">
<td>2		</td>
<td>FDFLTORDER		</td>
<td>Constant for determining endieness.  2.345 is correct.
</td></tr>
<tr style="background-color: lightyellow;">
<td>3-8		</td>
<td>unused		</td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>9		</td>
<td>FDDIMCOUNT		</td>
<td>Number of dimensions in complete data
</td></tr>
<tr style="background-color: lightgreen;">
<td> 10 </td>
<td>FDF3OBS      </td>
<td>Obs Freq MHz.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 11 </td>
<td>FDF3SW       </td>
<td>Sweep Width Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 12 </td>
<td>FDF3ORIG     </td>
<td>Axis Origin (Last Point), Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 13 </td>
<td>FDF3FTFLAG   </td>
<td>1=Freq Domain 0=Time Domain.
</td></tr>
<tr style="background-color: lightyellow;">
<td> 14 </td>
<td>FDPLANELOC   </td>
<td>Location of this plane; currently unused
</td></tr>
<tr style="background-color: lightgreen;">
<td> 15 </td>
<td>FDF3SIZE     </td>
<td>Number of points in dimension.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 16-17 </td>
<td>FDF2LABEL    </td>
<td>8-char Axis Label.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 18-19 </td>
<td>FDF1LABEL    </td>
<td>8-char Axis Label.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 20-21 </td>
<td>FDF3LABEL    </td>
<td>8-char Axis Label.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 22-23 </td>
<td>FDF4LABEL    </td>
<td>8-char Axis Label.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 24    </td>
<td>FDDIMORDER1  </td>
<td>Dimension stored in X-Axis.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 25    </td>
<td>FDDIMORDER2  </td>
<td>Dimension stored in Y-Axis.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 26    </td>
<td>FDDIMORDER3  </td>
<td>Dimension stored in Z-Axis.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 27    </td>
<td>FDDIMORDER4  </td>
<td>Dimension stored in A-Axis.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 28 </td>
<td>FDF4OBS      </td>
<td>Obs Freq MHz.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 29 </td>
<td>FDF4SW       </td>
<td>Sweep Width Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 30 </td>
<td>FDF4ORIG     </td>
<td>Axis Origin (Last Point), Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 31 </td>
<td>FDF4FTFLAG   </td>
<td>1=Freq Domain 0=Time Domain.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 32 </td>
<td>FDF4SIZE     </td>
<td>Number of points in dimension.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 40 </td>
<td>FDDMXVAL     </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 41 </td>
<td>FDDMXFLAG    </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 42 </td>
<td>FDDELTATR    </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 45	</td>
<td> FDNUSDIM      </td>
<td> Unexpanded NUS dimensions.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 50 </td>
<td>FDF3APOD     </td>
<td>Current valid time-domain size.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 51 </td>
<td>FDF3QUADFLAG </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 53 </td>
<td>FDF4APOD     </td>
<td>Current valid time-domain size.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 54 </td>
<td>FDF4QUADFLAG </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 55 </td>
<td>FDF1QUADFLAG </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 56 </td>
<td>FDF2QUADFLAG </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 57	</td>
<td> FDPIPEFLAG     </td>
<td> Dimension code of data stream.
</td></tr>
<tr style="background-color: lightyellow;">
<td> 58 </td>
<td>FDF3UNITS    </td>
<td>
</td></tr>
<tr style="background-color: lightyellow;">
<td> 59 </td>
<td>FDF4UNITS    </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 60 </td>
<td>FDF3P0       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 61 </td>
<td>FDF3P1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 62 </td>
<td>FDF4P0       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 63 </td>
<td>FDF4P1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 64 </td>
<td>FDF2AQSIGN   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 65	</td>
<td> FDPARTITION   </td>
<td> Slice count for server mode.   Added for NMRPipe
</td></tr>
<tr style="background-color: lightgreen;">
<td> 66 </td>
<td>FDF2CAR      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 67 </td>
<td>FDF1CAR      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 68 </td>
<td>FDF3CAR      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 69 </td>
<td>FDF4CAR      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 70	</td>
<td> FDUSER1      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 71	</td>
<td> FDUSER2      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 72	</td>
<td> FDUSER3      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 73	</td>
<td> FDUSER4      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 74	</td>
<td> FDUSER5      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 75	</td>
<td> FDPIPECOUNT    </td>
<td> Number of functions in pipe.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 76	</td>
<td> FDUSER6      </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 77	</td>
<td> FDFIRSTPLANE  </td>
<td> First Z-Plane in subset.       Added for NMRPipe
</td></tr>
<tr style="background-color: lightgreen;">
<td> 78	</td>
<td> FDLASTPLANE   </td>
<td> Last Z-Plane in subset.        Added for NMRPipe
</td></tr>
<tr style="background-color: lightgreen;">
<td> 79 </td>
<td>FDF2CENTER   </td>
<td>Point where carrier freq is referenced.  May be outside datasize.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 80 </td>
<td>FDF1CENTER   </td>
<td>Point where carrier freq is referenced.  May be outside datasize.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 81 </td>
<td>FDF3CENTER   </td>
<td>Point where carrier freq is referenced.  May be outside datasize.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 82 </td>
<td>FDF4CENTER   </td>
<td>Point where carrier freq is referenced.  May be outside datasize.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 95 </td>
<td>FDF2APOD     </td>
<td>Current valid time-domain size.
</td></tr>
<tr style="background-color: lightgreen;">
<td> 96 </td>
<td>FDF2FTSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 97	</td>
<td> FDREALSIZE    </td>
<td> Number of valid time-domain pts (obsolete).
</td></tr>
<tr style="background-color: lightgreen;">
<td> 98 </td>
<td>FDF1FTSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td> 99	</td>
<td> FDSIZE        </td>
<td>I.
</td></tr>
<tr style="background-color: lightgreen;">
<td>100 </td>
<td>FDF2SW       </td>
<td>Sweep Width Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td>101 </td>
<td>FDF2ORIG     </td>
<td>Axis Origin (Last Point), Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td>106	</td>
<td> FDQUADFLAG    </td>
<td> See Data Type codes below.
</td></tr>
<tr style="background-color: lightgreen;">
<td>108 </td>
<td>FDF2ZF       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>109 </td>
<td>FDF2P0       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>110 </td>
<td>FDF2P1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>111 </td>
<td>FDF2LB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>119 </td>
<td>FDF2OBS      </td>
<td>Obs Freq MHz.
</td></tr>
<tr style="background-color: lightgreen;">
<td>135	</td>
<td> FDMCFLAG       </td>
<td> Magnitude Calculation performed.
</td></tr>
<tr style="background-color: lightyellow;">
<td>152 </td>
<td>FDF2UNITS    </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>153	</td>
<td> FDNOISE        </td>
<td> Used to contain an RMS noise estimate.
</td></tr>
<tr style="background-color: lightgreen;">
<td>157	</td>
<td> FDTEMPERATURE  </td>
<td> Temperature, K.
</td></tr>
<tr style="background-color: lightgreen;">
<td>158	</td>
<td> FDPRESSURE     </td>
<td> Pressure, Pascal.
</td></tr>
<tr style="background-color: lightgreen;">
<td>180	</td>
<td> FDRANK         </td>
<td> Estimate of matrix rank; Added for NMRPipe.
</td></tr>
<tr style="background-color: lightgreen;">
<td>199	</td>
<td> FDTAU          </td>
<td> A Tau value (for spectral series).
</td></tr>
<tr style="background-color: lightgreen;">
<td>200 </td>
<td>FDF3FTSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>201 </td>
<td>FDF4FTSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>218 </td>
<td>FDF1OBS      </td>
<td>Obs Freq MHz.
</td></tr>
<tr style="background-color: lightgreen;">
<td>219	</td>
<td> FDSPECNUM     </td>
<td> Number of complex 1D slices in file.
</td></tr>
<tr style="background-color: lightgreen;">
<td>220 </td>
<td>FDF2FTFLAG   </td>
<td>1=Freq Domain 0=Time Domain.
</td></tr>
<tr style="background-color: lightgreen;">
<td>221	</td>
<td> FDTRANSPOSED  </td>
<td> 1=Transposed, 0=Not Transposed.
</td></tr>
<tr style="background-color: lightgreen;">
<td>222 </td>
<td>FDF1FTFLAG   </td>
<td>1=Freq Domain 0=Time Domain.
</td></tr>
<tr style="background-color: lightgreen;">
<td>229 </td>
<td>FDF1SW       </td>
<td>Sweep Width Hz.
</td></tr>
<tr style="background-color: lightyellow;">
<td>234 </td>
<td>FDF1UNITS    </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>243 </td>
<td>FDF1LB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>245 </td>
<td>FDF1P0       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>246 </td>
<td>FDF1P1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>247	</td>
<td> FDMAX         </td>
<td> Max value in real part of data.
</td></tr>
<tr style="background-color: lightgreen;">
<td>248	</td>
<td> FDMIN         </td>
<td> Min value in real part of data.
</td></tr>
<tr style="background-color: lightgreen;">
<td>249 </td>
<td>FDF1ORIG     </td>
<td>Axis Origin (Last Point), Hz.
</td></tr>
<tr style="background-color: lightgreen;">
<td>250	</td>
<td> FDSCALEFLAG   </td>
<td> 1 if FDMAX and FDMIN are valid.
</td></tr>
<tr style="background-color: lightgreen;">
<td>251	</td>
<td> FDDISPMAX     </td>
<td> Max value, used for display generation.
</td></tr>
<tr style="background-color: lightgreen;">
<td>252	</td>
<td> FDDISPMIN     </td>
<td> Min value, used for display generation.
</td></tr>
<tr style="background-color: lightgreen;">
<td>253	</td>
<td> FDPTHRESH     </td>
<td> Positive threshold for peak detection.
</td></tr>
<tr style="background-color: lightgreen;">
<td>254	</td>
<td> FDNTHRESH     </td>
<td> Negative threshold for peak detection.
</td></tr>
<tr style="background-color: lightgreen;">
<td>256	</td>
<td> FD2DPHASE     </td>
<td> See 2D Plane Type codes below.
</td></tr>
<tr style="background-color: lightgreen;">
<td>257 </td>
<td>FDF2X1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>258 </td>
<td>FDF2XN       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>259 </td>
<td>FDF1X1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>260 </td>
<td>FDF1XN       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>261 </td>
<td>FDF3X1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>262 </td>
<td>FDF3XN       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>263 </td>
<td>FDF4X1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>264 </td>
<td>FDF4XN       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>266	</td>
<td> FDDOMINFO      </td>
<td> Spectral/Spatial Flags. Added for NMRPipe.
</td></tr>
<tr style="background-color: lightgreen;">
<td>267	</td>
<td> FDMETHINFO     </td>
<td> FT/Direct Flags. Added for NMRPipe.
</td></tr>
<tr style="background-color: lightgreen;">
<td>283	</td>
<td> FDHOURS      </td>
<td>Time: hours
</td></tr>
<tr style="background-color: lightgreen;">
<td>284	</td>
<td> FDMINS       </td>
<td>Time: minutes
</td></tr>
<tr style="background-color: lightgreen;">
<td>285	</td>
<td> FDSECS       </td>
<td>Time: seconds
</td></tr>
<tr style="background-color: lightyellow;">
<td>286-289 </td>
<td> FDSRCNAME      </td>
<td> char srcFile[16]  (seems blank)
</td></tr>
<tr style="background-color: lightyellow;">
<td>290-293 </td>
<td> FDUSERNAME     </td>
<td> char uName[16]    (seems blank)
</td></tr>
<tr style="background-color: lightgreen;">
<td>294	</td>
<td> FDMONTH      </td>
<td>Date: month
</td></tr>
<tr style="background-color: lightgreen;">
<td>295	</td>
<td> FDDAY        </td>
<td>Date: day
</td></tr>
<tr style="background-color: lightgreen;">
<td>296	</td>
<td> FDYEAR       </td>
<td>Date: year
</td></tr>
<tr style="background-color: lightyellow;">
<td>297-311 </td>
<td> FDTITLE        </td>
<td> char title[60]    (seems blank)
</td></tr>
<tr style="background-color: lightyellow;">
<td>312-351 </td>
<td> FDCOMMENT      </td>
<td> char comment[160] (seems blank)
</td></tr>
<tr style="background-color: lightgreen;">
<td>359	</td>
<td> FDLASTBLOCK  </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>360	</td>
<td> FDCONTBLOCK  </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>361	</td>
<td> FDBASEBLOCK  </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>362	</td>
<td> FDPEAKBLOCK  </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>363	</td>
<td> FDBMAPBLOCK  </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>364	</td>
<td> FDHISTBLOCK  </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>365	</td>
<td> FD1DBLOCK    </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>370	</td>
<td> FDSCORE        </td>
<td> Added for screening score etc.
</td></tr>
<tr style="background-color: lightgreen;">
<td>371	</td>
<td> FDSCANS        </td>
<td> Number of Scans per 1D.
</td></tr>
<tr style="background-color: lightgreen;">
<td>372 </td>
<td>FDF3LB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>373 </td>
<td>FDF4LB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>374 </td>
<td>FDF2GB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>375 </td>
<td>FDF1GB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>376 </td>
<td>FDF3GB       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>377 </td>
<td>FDF4GB       </td>
<td>
</td></tr>
<tr style="background-color: lightyellow;">
<td>378 </td>
<td>FDF2OBSMID   </td>
<td>
</td></tr>
<tr style="background-color: lightyellow;">
<td>379 </td>
<td>FDF1OBSMID   </td>
<td>
</td></tr>
<tr style="background-color: lightyellow;">
<td>380 </td>
<td>FDF3OBSMID   </td>
<td>
</td></tr>
<tr style="background-color: lightyellow;">
<td>381 </td>
<td>FDF4OBSMID   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>382 </td>
<td>FDF2GOFF     </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>383 </td>
<td>FDF1GOFF     </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>384 </td>
<td>FDF3GOFF     </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>385 </td>
<td>FDF4GOFF     </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>386 </td>
<td>FDF2TDSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>387 </td>
<td>FDF1TDSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>388 </td>
<td>FDF3TDSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>389 </td>
<td>FDF4TDSIZE   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>399	</td>
<td> FD2DVIRGIN     </td>
<td> 0=Data never accessed, header never adjusted.
</td></tr>
<tr style="background-color: lightgreen;">
<td>400 </td>
<td>FDF3APODCODE </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>401 </td>
<td>FDF3APODQ1   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>402 </td>
<td>FDF3APODQ2   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>403 </td>
<td>FDF3APODQ3   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>404 </td>
<td>FDF3C1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>405 </td>
<td>FDF4APODCODE </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>406 </td>
<td>FDF4APODQ1   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>407 </td>
<td>FDF4APODQ2   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>408 </td>
<td>FDF4APODQ3   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>409 </td>
<td>FDF4C1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>413 </td>
<td>FDF2APODCODE </td>
<td> GMB=7, SP=1
</td></tr>
<tr style="background-color: lightgreen;">
<td>414 </td>
<td>FDF1APODCODE </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>415 </td>
<td>FDF2APODQ1   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>416 </td>
<td>FDF2APODQ2   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>417 </td>
<td>FDF2APODQ3   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>418 </td>
<td>FDF2C1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>419 </td>
<td>FDF2APODDF   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>420 </td>
<td>FDF1APODQ1   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>421 </td>
<td>FDF1APODQ2   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>422 </td>
<td>FDF1APODQ3   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>423 </td>
<td>FDF1C1       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>428 </td>
<td>FDF1APOD     </td>
<td>Current valid time-domain size.
</td></tr>
<tr style="background-color: lightgreen;">
<td>437 </td>
<td>FDF1ZF       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>438 </td>
<td>FDF3ZF       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>439 </td>
<td>FDF4ZF       </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>442	</td>
<td> FDFILECOUNT    </td>
<td> Number of files in complete data.
</td></tr>
<tr style="background-color: lightgreen;">
<td>443	</td>
<td> FDSLICECOUNT0  </td>
<td> Encodes number of 1D slices in stream.
</td></tr>
<tr style="background-color: lightgreen;">
<td>444	</td>
<td> FDTHREADCOUNT  </td>
<td> Multi-Thread Mode: Number of Threads.
</td></tr>
<tr style="background-color: lightgreen;">
<td>445	</td>
<td> FDTHREADID     </td>
<td> Multi-Thread Mode: Thread ID, First = 0.
</td></tr>
<tr style="background-color: lightgreen;">
<td>446	</td>
<td> FDSLICECOUNT1  </td>
<td> Encodes number of 1D slices in stream.
</td></tr>
<tr style="background-color: lightgreen;">
<td>447	</td>
<td> FDCUBEFLAG     </td>
<td> Data is 3D cube file series.
</td></tr>
<tr style="background-color: lightyellow;">
<td>464-471	</td>
<td> FDOPERNAME     </td>
<td> char oName[32] (seems blank)
</td></tr>
<tr style="background-color: lightgreen;">
<td>475 </td>
<td>FDF1AQSIGN   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>476 </td>
<td>FDF3AQSIGN   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>477 </td>
<td>FDF4AQSIGN   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>480 </td>
<td>FDF2OFFPPM   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>481 </td>
<td>FDF1OFFPPM   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>482 </td>
<td>FDF3OFFPPM   </td>
<td>
</td></tr>
<tr style="background-color: lightgreen;">
<td>483 </td>
<td>FDF4OFFPPM   </td>
<td>
</td></tr></table>