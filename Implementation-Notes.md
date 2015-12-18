There is a pretty close linkage between the structure of the library and the NITF file structure. Read MIL-STD-2500C if none of this makes sense.

Each of the subheader types is reflected in an interface and implementation. To share common implementation parts for the subheaders, we have some shared abstract classes and associated interfaces too. The main header also shares some of that common code.

|Segment        |MIL-STD-2500C part |Interface                     | Implementation                   |
|---------------|-------------------|------------------------------|----------------------------------|
|Main           |Table A-1          |                              |Nitf                              |
|Image          |Table A-3          |                              |                                  |
|Graphic        |Table A-5          |                              |                                  |
|Text           |Table A-6          |                              |                                  |
|Data Extension |Table A-8          |NitfDataExtensionSegmentHeader|NitfDataExtensionSegmentHeaderImpl|

The implementations of most segments extends AbstractCommonNitfSegment. AbstractCommonNitfSegment extends AbstractNitfSegment.

The interfaces of most segments extend CommonNitfSegment.