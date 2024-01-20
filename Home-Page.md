
import { expect, Locator, Page } from '@playwright/test';

export default class BrokerHomePage {
  readonly page: Page;
  readonly loader: Locator;
  readonly getaQuoteBtn: Locator;

  // Locators or Elements
  constructor(page: Page) {
    this.page = page;
    this.loader = page.locator('div.loader');
    this.getaQuoteBtn = page.locator('a#ctl00_cphBrokerMain_ucBrokerPostLogin_hlGetAnInstantQuote');
  }

  // Functions or Methods
  async clickGetaQuote() {
    await this.getaQuoteBtn.click();
    await this.loader.waitFor({ state: 'visible' });
    await this.loader.waitFor({ state: 'hidden' });
  }
}

===========================