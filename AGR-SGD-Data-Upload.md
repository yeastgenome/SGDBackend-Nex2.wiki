## How to upload SGD-Data to AGR

After the data is validated and consensus is reached that the data is ready for release. AGR uses the following steps to get the data to AGR-AWS. Reference page [here](https://github.com/alliance-genome/agr_schemas/wiki/Uploading-MOD-data-to-S3). 

1. Setup AWS CLI environment on your machine.
   * [Installation](https://docs.aws.amazon.com/cli/latest/userguide/installing.html)
   * [Credentials](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html) 

2. Talk to Stuart or Devops team at AGR to have your public key added to AWS. This grants permission to upload to the cloud.

3. Naming a tarball file
   * `<mod-name>_<AGR-schema-version>_<upload-version>.tar.gz` = SGD_1.0.0.3_1
   *    `<mod-name> = SGD` 
   *   `<AGR-schema-version> = 1.0.0.3`
   *    `<upload-version> = 1 (increments of 1 and starts at 1)`
4. Naming files inside your data folder
   #### We submit the following data files to AGR at the moment(subject to change) 
   * <mod_name>_<AGR-schema-version>_data-type>.suffix
   * `SGD_1.0.0.3_BGI.json`
   * `SGD_1.0.0.3_disease.daf.json`
   * `SGD_1.0.0.3_phenotype.json`
   * `SGD_1.0.0.3_GFF.gff3`

4. Create tarball file
   * `tar -czvf name-of-archive.tar.gz /path/to/your-directory/containing/files`
   * Run in your terminal: `tar -czvf SGD_1.0.0.3_1.tar.gz ./SGD_1.0.0.3_1`

5. Uploading to AWS
   * Assuming you have aws setup in your local environment. The following command uploads data to aws
   * Run in your terminal: `aws s3 SGD_1.0.0.3_1.tar.gz s3://mod-datadumps/`
