If you see this exception when attempting to add a deck to the game:

sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target

it might be due to Java not realising that CardCast has a certificate signed by a valid root CA. This is because Java might not have the root CA's certificate installed in its default keystore. To fix this you can follow the steps outlined in this link [http://magicmonster.com/kb/prg/java/ssl/pkix_path_building_failed.html](http://magicmonster.com/kb/prg/java/ssl/pkix_path_building_failed.html)

Basically it goes through the steps required to add a new root CA to Java.