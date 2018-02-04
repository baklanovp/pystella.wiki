 % swd.py -h                                                                                                                                                                                                0:15:27
usage: swd.py [-h] [-i Model name] [-p PATH] [--rnorm RNORM] [--vnorm VNORM]
              [--lumnorm LUMNORM] [-t TIMES] [-c] [--uph] [--mult] [-s] [-w]

Process Stella Shock Wave Details.

optional arguments:
  -h, --help            show this help message and exit
  -i Model name, --input Model name
                        Key -i can be used multiple times
  -p PATH, --path PATH  Model directory
  --rnorm RNORM         Radius normalization, example: 'm' or 'sun' or 1e13
  --vnorm VNORM         Velocity normalization, example: 1e8
  --lumnorm LUMNORM     Luminously normalization, example: 1e40
  -t TIMES, --time TIMES
                        Plot shock wave snap for selected time moments.
                        Default: 2:10:50
  -c                    Store a constant value
  --uph                 To compute the photospheric velocity
  --mult                To make cartoon for evolution. Use: ffmpeg -framerate
                        4 -i img%04d.png -c:v libx264 -r 30 out.mp4 convert
                        -quality 100 img*.png out.mp4
  -s, --save            To save the result plot to pdf-file. Format:
                        swd_[name]_t[times].pdf.
  -w, --write           To write the data to txt-file.