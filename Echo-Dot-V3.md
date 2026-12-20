There are two versions of this device:
* the initial version use a combined eMMC + DRAM chip (eMCP), which makes it similar to the Echo Dot 2nd generation
* the revamped model use separate DRAM and a smaller capacity raw NAND chip

## First version: Donut
Model number D9N29T, codename 'Donut', FCC ID 2AOAG-3668 & main logic board ID of either 30-003912 or 30-004073.
Can be easily hacked using r0rtiz's method.

## Second version: Crumpet
Model number C78MP8, codename 'Crumpet', FCC ID 2ARIW-2778, MLB ID 30-004397  
The Echo Dot with Clock shares PCBs but comes with a different model number of 36EBT3 & FCC ID 2ASD2-7483.  
Due to space constraints it runs a stripped-down version of Fire OS (Android).  
No hack is yet available.

## Resources
* [Dennis Giese, Guevara Noubir: Amazon Echo Dot or the Reverberating Secrets of IoT Devices](https://dl.acm.org/doi/10.1145/3448300.3467820)  
(main focus of this paper was the eMMC model D9N29T - except for a tiny mistake: Figure 3 shows the testpoints for a C78MP8)
* [Brian Dorey: Echo Dot 3rd Gen Digging Deeper](https://www.briandorey.com/post/echo-dot-3rd-gen-digging-deeper) (D9N29T model)
* [Brian Dorey: Amazon Echo Dot 3rd Gen Smart Speaker with Clock Teardown](https://www.briandorey.com/post/echo-dot-3rd-gen-smart-speaker-with-clock-teardown) (36EBT3 model, same PCBs as the C78MP8)
* [r0rtiz: Amazon Echo Dot 3rd Gen Unlock/TWRP/Unbrick](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-dot-3rd-gen-2018-donut.4801400/)  (D9N29T model, first-version hardware only)


## Notes:
* Holding the dot button and minus button during boot presents a different boot mode.
