# Under Construction
This documentation is a work in progress. Before releasing Beiwe as Open Source, the Onnela Lab setup all studies without developing any documentation and our developer similarly worked without documentation such as when configuring the Beiwe backend administrators. We will add salient information like this for Open Source Users here.

## Here’s a quick video showing how we set up Beiwe studies
https://www.dropbox.com/s/qvm9es35jtg8que/Beiwe%20Study%20Creation_2019.mov?dl=0

Recommended setting: Test data

From the setup screen:

This study involves:

Test data: researchers will be able to download raw data and processed data output from the Data Analysis Pipeline. Use this setting for testing and debugging.

Production data: researchers will only be able to download processed data output from the Data Analysis Pipeline. This setting is higher security. Use this setting if your study will involve actual patient data.

While the ultimate goal is to configure studies as production data so that potentially identifyable GPS data isn't downloadable, the Onnela Lab continues to use the raw data for methods development.  If you have the data analysis pipeline set up then it may be reasonable to use the production data setting. We developed the production data setting for future use.

Please check here for more information:
https://github.com/onnela-lab/beiwe-backend/issues/54#issuecomment-474930689

## Sample Study Settings 
![Sample Study Settings][settings]

[settings]: https://www.dropbox.com/s/9dl47r43frkg8ia/Beiwe%20sample%20settings.PNG "Beiwe sample study settings"

https://www.dropbox.com/s/9dl47r43frkg8ia/Beiwe%20sample%20settings.PNG?dl=0

Items of note:
#### Allow data upload over a cellular data plan 
Recommended setting: Leave unchecked.

This is typically NOT checked as it is potentially costly to study participants. If you plan to reimburse study participants for data use, this may be a reasonable approach.

#### Use anonymized phone number and MAC address encryption 
Recommended setting:  Check

This should be checked for all studies after 2018.  The original implementation of phone number and MAC address hashing was found to be potentially vulnerable to a brute force attack. The box may be unchecked indicating an old study.  