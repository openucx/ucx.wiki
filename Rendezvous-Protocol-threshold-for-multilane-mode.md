Assumptions: 
1. Sender & receiver are configured by same manner & using same HW (latency, registration costs, etc. on both sides are equal).
2. Eager & RNDV protocols use different lanes
3. Cost of transfer single message is latency + overhead

Definitions:
* ecost/rcost – eager/rndv registration cost
* egro/rgro – eager/rndv registration growth
* ebw/rbw – eager/rndv bandwidth
* eover/rover – eager/rndv overhead
* elat/rlat – eager/rndv latency
* etime/rtime – eager/rndv delivery time
* d - differentiate factor (bit less 1)

_*bw=&sum;<sub>n</sub><sup>0</sup>lane<sub>i</sub>&rarr;bandwidth*_

_*cost=&sum;<sub>n</sub><sup>0</sup>md<sub>i</sub>&rarr;registration cost*_

_*gro=&sum;<sub>n</sub><sup>0</sup>md<sub>i</sub>&rarr;registration grow*_


Eager protocol (zcopy):
1. Registration (eager reg cost + size * eager reg grow)
2. Transfer (size/bw + eager overhead + eager latency)

	_*EAGER:etime = ecost + size &bull; egro + <sup>size</sup>&frasl;<sub>ebw</sub>+eover*_

RNDV AM protocol (zcopy):
1. Registration on sender size (rndv reg cost + size * rndv reg grow)
2. RTS (rndv latency + rndv overhead)
3. RTR (rndv latency + rndv overhead)
4. Transfer (size/bw + rndv latency + rndv overhead + rndv latency)

	_*AM:rtime=d(rcost + size &bull; rgro + 4rlat + 3rover + <sup>size</sup>&frasl;<sub>rbw</sub>)*_

RNDV RMA protocol (get):
1. Registration on sender size (rndv reg cost + size * rndv reg grow)
2. RTS (rndv latency + rndv overhead)
3. Registration on receiver size (rndv reg cost + size * rndv reg grow)
4. Transfer (size/bw + rndv latency + rndv overhead + rndv latency)
5. ACK (rndv latency + rndv overhead)

	_*RMA:rtime=d(2(rcost + size &bull; rgro) + 4rlat + 3rover + <sup>size</sup>&frasl;<sub>rbw</sub>)*_ 

To unify RNDV formulas let’s add one more argument: rrc – **r**eceive **r**egistration **c**ost, which is _0_ for AM RNDV and _1_ for RMA RNDV, then RNDV time may be calculated as:
_*<p>RNDV:rtime=d((1+rrc)(rcost + size &bull; rgro) + 4rlat + 3rover + <sup>size</sup>&frasl;<sub>rbw</sub>)</p>*_

Transformations:
_<p>EAGER:etime = ecost + size &bull; egro + <sup>size</sup>&frasl;<sub>ebw</sub>+ eover = size(egro+<sup>1</sup>&frasl;<sub>ebw</sub>)+ ecost + eover</p>_
_<p>RNDV:rtime=d((1 + rrc)(rcost + size &bull; rgro) + 4rlat + 3rover + <sup>size</sup>&frasl;<sub>rbw</sub>) = 
d(size&bull;rgro(1 + rrc)+rcost(1 + rrc) + 4rlat + 3rover + <sup>size</sup>&frasl;<sub>rbw</sub>) = 
d(size(rgro(1 + rrc) + <sup>1</sup>&frasl;<sub>rbw</sub>) + rcost(1 + rrc) + 4rlat + 3rover) = 
size &bull; d(rgro(1 + rrc) + <sup>1</sup>&frasl;<sub>rbw</sub>) + d(rcost(1 + rrc) + 4rlat + 3rover)</p>_
Have equation:
_<p>etime == rtime</p>_

_<p>size(egro + <sup>1</sup>&frasl;<sub>ebw</sub>) + ecost + eover = size &bull; d(rgro(1 + rrc) + <sup>1</sup>&frasl;<sub>rbw</sub>) + d(rcost(1 + rrc) + 4rlat + 3rover)</p>_

_<p>size(egro + <sup>1</sup>&frasl;<sub>ebw</sub>) - size &bull; d(rgro(1 + rrc) + <sup>1</sup>&frasl;<sub>rbw</sub>)
 = d(rcost(1 + rrc) + 4rlat + 3rover) - ecost - eover</p>_

_<p>size(egro + <sup>1</sup>&frasl;<sub>ebw</sub> - d(rgro(1 + rrc) + <sup>1</sup>&frasl;<sub>rbw</sub>)) = d(rcost(1 + rrc) + 4rlat + 3rover) - ecost - eover</p>_

_<p>size = <sup>d(rcost(1 + rrc) + 4rlat + 3rover) - ecost - eover</sup>&frasl;<sub>egro + <sup>1</sup>&frasl;<sub>ebw</sub> - d(rgro(1 + rrc) + <sup>1</sup>&frasl;<sub>rbw</sub>)</sub></p>_

