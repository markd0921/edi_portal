📘 EDI Test Portal: Partner Onboarding Guide
Welcome to the Self-Service EDI Validation Portal. This tool is designed to help you test your X12 transportation documents (204, 210, 214) against our specific business requirements before moving to production.

1. Preparation
Before you begin testing, ensure your file meets the basic X12 structural requirements:

Separators: Use * as the element separator.

Terminators: Use ~ as the segment terminator.

ISA ID: Ensure your Sender ID (ISA06) is correctly populated.

2. How to Test Your File
Select Document Type: Use the dropdown menu to select the transaction set you are testing (e.g., 204 Load Tender).

Download Sample (Optional): Click "Download Perfect Sample" in the sidebar to see an example of a file that meets all our criteria.

Upload: Drag your .edi or .txt file into the upload zone or click to browse.

Review Results: * Green (Pass): Your file is compliant! You may now proceed to the next step.

Red (Fail): Review the File Inspector at the bottom. The portal will highlight the specific lines causing the error.

3. Key Validation Rules
To receive a "PASS" status, your file must satisfy these "Must-Have" criteria:

Date Formats: All dates must follow the CCYYMMDD format.

Weight: Total weight in the AT8 segment must be a positive numeric value.

References: At least one L11 segment containing a Purchase Order (PO) or Booking Number (BN) must be present.

Geography: All N4 segments must contain a valid 5 or 9-digit US Zip Code.

4. Finalizing Your Test
Once you achieve a "PASS" status:

Click "Print Compliance Report".

Save the report as a PDF.

Email the PDF to our onboarding team at edi-support@yourcompany.com.
