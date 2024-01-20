import { expect, Locator, Page } from '@playwright/test';

export default class BrokerHelpLoginPage {
  readonly page: Page;
  readonly loader: Locator;
  readonly brokerId: Locator;
  readonly submitBtn: Locator;

  // Locators or Elements
  constructor(page: Page) {
    this.page = page;
    this.loader = page.locator('div.loader');
    this.brokerId = page.locator('input#ctl00_cphBrokerMain_txtBrokerVueId');
    this.submitBtn = page.locator('a#ctl00_cphBrokerMain_lbSubmit');
  }

  // Functions or Methods
  async navigateToBrokerHelpPage() {
    await this.page.goto(process.env.BASE_URL);
  }

  async fillBrokerId(brokerId: string) {
    await this.brokerId.fill(brokerId);
  }

  async clickSubmit() {
    await this.submitBtn.click();
    await this.page.waitForLoadState();
  }
}

