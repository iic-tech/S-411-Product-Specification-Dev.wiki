S411 Version 1.2 is the needed update from S-100 Version-1 used in S411-Ver1. to the now actual S100 Version 5. 
The ice objects with their attributes used in Version 1 are sometimes not very suitable for automatic processing and some object, almost newer used in operational ice charts, are to complicated and sometimes can stand for the same physical feature also expressed in another object (this can also lead to contradictory informations if both attributes are used.
In the following there is a list of possible changes in the objects catalog to streamline the catalog.

Working on improving the S-411 standard, making it easy to work with (from a programmer’s view point) and ensuring the unambiguousness of the information given, I did come up with some possible improvements in the coding of the ice objects catalog.

## ICEAPC,ICESOD,ICEFLZ
If present these attributes should have the same length, a full ice egg would correspond to 5 values but also more values should be possible (although with much more values the producer should consider splitting the polygon).  The two additional values of ICEAPC and ICEFLZ correspond to the Egg code values Sd and S0. These can be defined without changes needed in other attributes. If Sd and S0 are only traces, the concentration should be defined as 02=open water (or using the proposed values 04=traces).
Up till now Floesize for Sd and S0 are defined, but if not known 99 should be used.
But the ISOSOD (stage of development) coding must be changed. Instead of defining the stage of development as a vector containing (S0,Sa,Sb,Sc,Sd) it will be defined as a vector containing at maximum (Sa,Sb,Sc,Sd,S0). In this way the tree first elements are defined according to the actual first three elements of ICEAPC (partial concentration) and ICEFLZ (floes sizes).
If we want to be backwards compatible we define that is ICESOD has one element more than ICEAPC the vector of ICESOD contains the stage of development in the order S0,Sa,Sb,… But we should encourage to use the new system. 

## ia_SFA, ia_SFB,ia_SFC and ia_FFA, ia_FFB,ia_FFC
How I see it, ia_SFA and ia_FFA, etc. should not be used at the same time as it does not make sense. The only difference of ia_FFa and ia_SFA is that with FF the ice is consolidated by younger ice with a stage of development SS1. 
So ia_SFA is just ia_FFA without SS1, or ia_FFa with SS1=80 (no stage of development) is really ia_SFA. Such defined, we can get rid of ia_SFA or ia_FFA without losing information.

## ICELSO
The definition of Lake ice stage of development differ from ICESOD; but given that also IA_SFA,.. or IA_FFB can be used there is some discrepancy, as the latter attributes use the definition as in ICESOD.
Changes as given above for ICESOD (order) should also apply here.

## ICEBRS
Brash ice is present here, in ICESOD and in ICEFLZ. 
Up till now nothing prevents brash ice to be more than once in ICESOD. To which partial concentration than ICEBRS corresponds to? If Brash ice is given in ICEFLZ (or ia_SFA) the thickness is know from ICESOD (if there defined and not given brash ice) or ia_SFA   

## Iceleads
Ice Lead identifies any fracture(s) or passage-way(s) through ice which is (are) navigable by surface vessels.
Are defined as 
line of ice lead I_LEAD (line) with
ICESOD; Stage of development
IA_OBN; the number of ice objects??
ICELWD; (width in meter)
IA_DMW; minimum width in meter
IA_DXW; maximum width in meter
and as 
ice lead ICELEA (Point) with
ICELOC; location, specific location or presence in area
ICELST (status, open, frozen.unknown); 
ICELWD (width in meter)
We can get rid of the special point feature, allowing also a line of length 0; so I_ILEAD can be point or line and even a polygon.
ICELOC will be added to I_LEAD, so also a line can just show presence in the area (with a line also showing the main lead direction). ICELST will be dropped, as it can be expressed as ICESOD. Allow also use of Attribute mean, min. and max. Ice thickness 
IA_OBN should only be used if ICELOC equals presence in the area and better be replaced by ICELFQ (frequency of ice leads)
ICELOR (Orientation of Leads or Fractures) can also be used if geometry is point.

## ICEfracture/ ICEcrack  
I_FRAL: ICESOD;IA_OBN; ICELWD; IA_DMW; IA_DXW
Line of Fracture: Any break or rupture through the ice cover, or through the single floe, 
resulting from deformation processes. Length may vary from a few 
meters to a few kilometers.
I_CRAC: ICESOD;IA_OBN; ICELWD; IA_DMW; IA_DXW
Line of Ice Crack identifies any ice breakup, but no passage-way(s) for 
surface vessels.
ICEFRA: ICELWD; ICEFTY, ICELOC; IA_OBN; ICESOD; IA_DMW; IA_DXW
is the point version of I_FRAL
All three objects can be incorporated into I_LEAD, with the distinction of it being a lead, fracture or crack coming over the width definition (still have to decide if mean ICELWD or maximum IADXW width).
Or LEAD as to have a minimum width of 10m, crack a maximum width of 1m and everything else is a fracture.

## Ridges
Could be Line of ice Ridge-12 or Ice Ridge/Hummock-24
I_RIDG: with ICERDV; ICERMH; ICERXH (line)
ICERDG: with ICERCN; ICERFQ; ICERMH; ICERXH, ICERDV (point)
Should be combined into one object with possible geometries point, line (polygon, that would be almost unused)
ICERCN=ice ridge concentration, ICERFQ=ridge frequency,
ICERDV=Classification, ICERMH=mean height, ICERXH=maximum height
At concentration is unclear ICERCN should be dropped. But include Location ICELOC and used similar as with leads.
Also allowing ICEKMD (Ice Keel Mean Depth) and ICEKXD (Ice Keel Maximum Depth) the Object class of ICEKEL ice keel(bummock can be combined into the ridge object. (a ridge should always have a keel and a keel have a ridge; if only up or downward extension is known the maximum height or depth is set to None=unknown
In addition also Attribute of orientation can be given (using ICELOR) and perhaps also width ICELWD. 

## Jammed Brash Barrier
JMDBRR with ICEBRS; ICELWD
At the moment is a line, but should also be allowed to be point or polygon
Therefore, add attribute ICELOC and also Ice Average Thickness ICETHK as well as minimum and maximum ice thickness 
ICEBRS can be dropped, ICESOD should be used (using new ID 71-74)

## Stage of Melt
This object could be dropped as the stage of melt is better expressed as attribute ICEMLT in seaice or lakeice.

## Strips and patches:
Keep, but also include in open water, respective open water with strips and patches.
But instead of ICESPC use ICEACT attribute?
Better to use icearea with ICEFLZ with new id stripes and patches.
Needs clarification with Sigrid-3 use, where Strips and patches are part of Floesize, but together with concentration. (so SA with 5Tenths and Floesize strips and pacthes with 1Tenth gives an ice covered areas of just 5%, or SA with 10Tenths and FA=patches with 2Tenth gives a total concentration of 2Tenths?) 

# Attributes:
Following attributes will be dropped:
IA_SFA,IA_SFB,IA_SFC      as ICESOD and ICEFLZ are now allowed to have more then 3 values 
IA_FFA,IA_FFB,IA_FFC   as almost unused and can partly be expressed by several ICESOD… together with the new ICECNS attribute. But if really needed one could also include attribute ICEBRA,IBRZB giving the second and third stage of development of the ice breccia (the first, thickess then given be ICESOD and the thinnest be ICECNS  
## ICESOD: 
Can be from 1 to 10 values, but the number of values must be the same as ICEAPC and ICEFLZ (except when used alone as in JMDBRR)
Include ID for thicker brash ice according to ICEBRS:
71 Thin Brash Ice <1 m
72 Medium Brash Ice 1 – 2 m
73 Thick Brash Ice >2 - 4 m
74 Very Thick Brash Ice >4 m
There is a restriction on values 70-74, that ICEFLZ as to be 02=brash ice
## ICEAPC
Can be from 1 to 10 values, but the number of values must be the same as ICESOD and ICEFLZ
Include ID for “traces”, (04?) which is less then open water and in summing up (to get ICEACT) counts as zero.
Include ID for “open water with stripes and patches”
ICESOD=98 implies ICEFLZ=10 or 11
## ICEFLZ
Can be from 1 to 10 values, but the number of values must be the same as ICEAPC and ICESOD
Include an ID for level ice(21 like in Sigrid-3), used only for ice up to 15cm thick. The ice can cover large areas as “one floe”, but can break easily, so no real floe size can be given.  Nilas should be level ice, new ice can be level ice (covering cracks and leads) or  pancake ice or also given as brash ice. 
Include an ID for stripes and patches
ICEFLZ=11 implies ICESOD=98
## ICELVL
Allow it to be also the same length as ICEAPC (or length=1 if the values stands for all partial concentrations) and make stronger distinction, from level/undeformed over different grades of deformation until heavily ridged (also somehow including rafting)
Undeformed, lightly rafted, rafted, heavily rafted, lightly ridged,  ridged, heavily ridged, rafted and ridged. Keep deformed as more general id. 

## ICECNS new!
Of length=1 or equal to ICEAPC
Denotes the ice to be consolidated, same ID as ICESOD to denote the thickness of ice consolidationg the floes of this partial concentration (clearly as to be equal or smaller then the _ICESOD of this partial concentration and cannot be 01=icefree or 98=glacier ice.
This gives some of the possibilities of IA_FFA,IA_FFB,IA_FFC, which are dropped.
