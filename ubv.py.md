 % ubv.py -h                                                                                                                                                                                                0:10:29
Usage:
  ubv.py [params]
  -b <bands:shift>: string, default: U-B-V-R-I, for example U-B-V-R-I-u-g-i-r-z-UVW1-UVW2.
     shift: to move lc along y-axe (minus is '_', for example -b R:2-V-I:_4-B:5 
  -i <model name>.  Example: cat_R450_M15_Ni007_E7
  -p <model directory>, default: ./
  -e <extinction, E(B-V)> is used to define A_nu, default: 0 
  -c <callback> [lcobs:fname:marker:dt:dm, velobs:fname:marker:dt:vnorm(1e8), popov[:R:M:E[FOE]:Mni]]. You can add parameters in format func:params
  -d <distance> [pc].  Default: 10 pc
  -g <single, grid, gridm, gridl> Select plot view.  single [default] = all models in one figure, grid = for each band separate figure.
  -o <is_axes_right>.  Default: empty string
  -m <magnification>.  Default: None, used for grav lens
  -q  turn off quiet mode: print info and additional plots
  -t  plot time points
  -s  <file-name> without extension. Save plot to pdf-file. Default: ubv_<file-name>.pdf
  -x  <xbeg:xend> - xlim, ex: 0:12. Default: None, used all days.
  -y  <ybeg:yend> - ylim, ex: 26:21. Default: None, used top-magnitude+-5.
  -v  <swd OR ttres> - plot model velocities computed from swd OR tt-res files.
  -w  write magnitudes to out-file. Use '1' for the default name of out-file
  -z <redshift>.  Default: 0
  --dt=<t_diff>  time difference between two spectra
  --curve-old  - use old procedure
  --curve-tt  - take curves from tt-file: UBVRI+bol
  -l  write plot label
  -h  print usage
   --- 
Available bands:
   BesB     BesI     BesR     BesU     BesV    
   F105W    F125W    F140W    F160W    F435W    F606W    F814W   
   HSCY     HSCg     HSCi     HSCr     HSCz    
   KaitB    KaitI    KaitR    KaitU    KaitV    Kepler  
   LcoH     LcoJ     LcoK    
   PS1g     PS1i     PS1r     PS1w     PS1y     PS1z    
   Sdssg    Sdssi    Sdssr    Sdssu    Sdssz    SwiftB   SwiftU   SwiftV  
   USNO40g  USNO40i  USNO40r  USNO40u  USNO40z  UVM2     UVW1     UVW2    
   bol     
   massH    massJ    massK   

Available aliases of bands: 
   i => Sdssi      u => Sdssu      g => Sdssg      J => massJ      z => Sdssz   
   U => BesU       V => BesV       I => BesI       r => Sdssr      R => BesR    
   H => massH      B => BesB       K => massK