1. Start here: https://github.com/idaholab/stork
2. Fork the Stork!
3. Choose a new application name. Consider the use of an acryonym. We are biased and prefer animal names for applications, but you are free to choose whatever name suits your needs.
4. Clone your fork using your new application name as the destination:

   ```
   git clone https://github.com/<username>/stork.git <new animal name>

   ```

5. Run the `make_new_application.sh` script.

Note: This script will modify your cloned repository preparing it for immediate use!
   ```
   cd stork
   ./make_new_application.sh <new application name>
   ```
6. Commit your changes back to your local repository and push
   ```
   git commit -a -m 'Beginning my new application'
   git push
   ```
7. Rename your repository on github.

## Resources:
Subscribe to our mailing list: moose-users@googlegroups.com
You are encouraged to send us pull requests if you would like to contribute back to the MOOSE project.