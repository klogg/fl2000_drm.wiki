## USB info

FL2000 implements Basic Device Profile (BDP) of USB Audio/Video Devices, which does not seem to work properly.

List of interfaces and descriptors is available [here](https://www.dropbox.com/scl/fi/iemhhjigr8337bfkknx7i/fl2000_interfaces_descriptors.ods?rlkey=rwpvummol18iju8zs3jazt3ml&st=brq2ncz5&dl=0). Data has some weird issues (unknown protocol number, wrong sizes for some descriptors, etc.) which probably is the root cause of impossibility to use FL2000 as AV device.

## PLL & clock settings

FL2000 has a poorly documented PLL settings, standard FL2000 driver has some weird 'big_table' with zillions of parameters. Empirically decoded parameters can be fond [here](https://www.dropbox.com/scl/fi/8cqtwukwlw1opin6vldrf/big_table_analysis.ods?rlkey=gkvi7fzehfwq0sti5r3wi4ihl&st=f0yzfs5l&dl=0)