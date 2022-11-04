This is a brief documentation of the Sub-Polarized Steganographic Codes.  
You could refer to this Wiki for a basic principle introduction and interface description.  

### About SPSC
SPSC is a steganographic coding scheme that is designed with polar codes and successive cancellation-based decoding schemes. Compared with Syndrome-Trellis Codes (STC), the SPSC has higher embedding efficiency with lower coding complexity.  

### Interface of the released SPSC
`(distortion, stego, n_msg_bits) = bspsc_embed(cover, costs, message, list_size=8, verbose=false)`  
|Parameter|Type|Description|
|----|----|----|
|cover|[in]|The array of cover, storage as int32, must be a 1\*N row vector|
|costs|[in]|The modification costs of cover, storage as single, must be a 1\*N of row vector|
|message|[in]|The array of message, storage as uint8, must be a 1*M of row vector|
|list_size|[in]|Optional, the list size of the encoder, the default value is 8|
|verbose|[in]|Optional, whether to display the steganographic coding information in detail or not, default is false|
|distortion|[out]|The total embedding distortion|
|stego|[out]|The array of stego, storage as int32|
|n_msg_bits|[out]|The total number of embedded message bits M|

`ext_msg = bspsc_extract(stego, n_msg_bits)`
|Parameter|Type|Description|
|----|----|----|
|stego|[in]|The array of stego, storage as int32, must be a 1*N row vector|
|n_msg_bits|[in]|The total number of embedded message bits M|
|ext_msg|[out]|The array of the extracted message, storage as uint8, which is a 1*M row vector|
