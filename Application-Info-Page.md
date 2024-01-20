import { expect, Locator, Page } from '@playwright/test';
import ENV from '../../utils/env';

export default class ApplicantInfoPage {
  readonly page: Page;
  readonly isMobile: boolean;
  readonly loader: Locator;
  readonly primaryFirstName: Locator;
  readonly primaryLastName: Locator;
  readonly primaryHeightFT: Locator;
  readonly primaryHeightIN: Locator;
  readonly primaryWeightLBS: Locator;
  readonly primaryEmailAdd: Locator;
  readonly primaryPhoneNum: Locator;
  readonly primaryOccupation: Locator;
  readonly primarySSN: Locator;
  readonly addressFld: Locator;
  readonly cityFld: Locator;
  readonly beneFirstName: Locator;
  readonly beneLastName: Locator;
  readonly beneRelationship: Locator;
  readonly beneDOB: Locator;
  readonly continueBtn: Locator;
  readonly useThisAddress: Locator;
  readonly contAsEntered: Locator;

  // Locators or Elements
  constructor(page: Page, isMobile: boolean) {
    this.page = page;
    this.isMobile = isMobile;
    this.loader = page.locator('.pageloader');
    this.primaryFirstName = page.locator('input#primary_firstName');
    this.primaryLastName = page.locator('input#primary_lastName');
    this.primaryHeightFT = page.locator('input#primary_height_feet');
    this.primaryHeightIN = page.locator('input#primary_height_inch');
    this.primaryWeightLBS = page.locator('input#primary_weight');
    this.primaryEmailAdd = page.locator('input#primary_emailAddress');
    this.primaryPhoneNum = page.locator('input#primary_phone');
    this.primaryOccupation = page.locator('input#primary_occupation');
    this.primarySSN = page.locator('input#primary_SSN');
    this.addressFld = page.locator('input#contactInfo_addressLine1');
    this.cityFld = page.locator('input#contactInfo_city');
    this.beneFirstName = page.locator('input#beneficiaryInfo_firstName');
    this.beneLastName = page.locator('input#beneficiaryInfo_lastName');
    this.beneRelationship = page.locator('input#beneficiaryInfo_relationship');
    this.beneDOB = page.locator('input#beneficiaryInfo_dob');
    this.continueBtn = page.locator('button', { hasText: 'Continue' });
    this.useThisAddress = page.locator('button', { hasText: 'Use This Address' });
    this.contAsEntered = page.locator('button', { hasText: 'Continue As Entered' });
  }

  // Functions or Methods
  // Enter Applicant Info
  async enterApplicantInfo() {
    await this.primaryFirstName.fill(ENV.PRIMARY_FIRSTNAME);
    await this.primaryLastName.fill(ENV.PRIMARY_LASTNAME);

    const primaryHtFt = await this.primaryHeightFT.isVisible();
    if (primaryHtFt == true) {
      await this.primaryHeightFT.fill(ENV.PRIMARY_HEIGHT_FT);
    }

    const primaryHtIn = await this.primaryHeightIN.isVisible();
    if (primaryHtIn == true) {
      await this.primaryHeightIN.fill(ENV.PRIMARY_HEIGHT_IN);
    }

    const primaryWtLbs = await this.primaryWeightLBS.isVisible();
    if (primaryWtLbs == true) {
      await this.primaryWeightLBS.fill(ENV.PRIMARY_WEIGHT_LBS);
    }

    await this.primaryEmailAdd.fill(ENV.PRIMARY_EMAILADD);
    await this.primaryPhoneNum.fill(ENV.PRIMARY_PHONENUM);

    const priOccupation = await this.primaryOccupation.isVisible();
    if (priOccupation == true) {
      await this.primaryOccupation.fill(ENV.PRIMARY_OCCUPATION);
    }

    const priSsn = await this.primarySSN.isVisible();
    if (priSsn == true) {
      await this.primarySSN.fill(ENV.PRIMARY_SSN);
    }

    // Contact Address
    await this.addressFld.fill(ENV.ADDRESS);
    await this.cityFld.fill(ENV.CITY);

    // Beneficiary Info
    const beneFname = await this.beneFirstName.isVisible();
    if (beneFname == true) {
      await this.beneFirstName.fill(ENV.BENEFICIARY_FIRSTNAME);
    }

    const beneLname = await this.beneLastName.isVisible();
    if (beneLname == true) {
      await this.beneLastName.fill(ENV.BENEFICIARY_LASTNAME);
    }

    const beneRel = await this.beneRelationship.isVisible();
    if (beneRel == true) {
      await this.beneRelationship.fill(ENV.BENEFICIARY_RELATIONSHIP);
    }

    const beneDob = await this.beneDOB.isVisible();
    if (beneDob == true) {
      await this.beneDOB.fill(ENV.BENEFICIARY_DOB);
    }
  }

  // Click Continue button
  async clickContinue() {
    await this.continueBtn.click();
    await this.loader.waitFor({ state: 'visible' });
    await this.loader.waitFor({ state: 'hidden' });
    // await this.page.waitForNavigation();

    const continueAsEntered = await this.contAsEntered.isVisible();
    if (continueAsEntered == true) {
      await this.contAsEntered.click();
      await this.loader.waitFor({ state: 'visible' });
      await this.loader.waitFor({ state: 'hidden' });

      await this.continueBtn.click();
      await this.loader.waitFor({ state: 'visible' });
      await this.loader.waitFor({ state: 'hidden' });
      await this.page.waitForLoadState();
    }

    const useThisAdd = await this.useThisAddress.isVisible();
    if (useThisAdd == true) {
      await this.useThisAddress.click();
      await this.loader.waitFor({ state: 'visible' });
      await this.loader.waitFor({ state: 'hidden' });

      await this.continueBtn.click();
      await this.loader.waitFor({ state: 'visible' });
      await this.loader.waitFor({ state: 'hidden' });
      await this.page.waitForLoadState();
    }
  }
}
