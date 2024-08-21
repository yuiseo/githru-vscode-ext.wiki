# e2e test - playwright
## 실행 방법
view 모듈을 열어 다음 명령어를 입력한다.
```bash
npm run test:e2e
```

## test 코드 살펴보기
```typescript
import { test, expect } from "@playwright/test";

// test 환경 정의
test.describe("home", () => {
  const CLICK_INDEX = 0;

  // test 환경 설정 -------------------------
  test.beforeEach(async ({ page }) => {
    await page.goto("/");
  });

  // test case 작성 ------------------------
  test("has title", async ({ page }) => {
    await expect(page).toHaveTitle(/Githru/);
  });

  test("when click cluster", async ({ page }) => {
    await page.waitForSelector("[data-testid=cluster-graph__container]", { state: "attached" });

    const childContainers = await page.$$("[data-testid=cluster-graph__container]");

    if (childContainers.length > CLICK_INDEX) {
      await childContainers[CLICK_INDEX].scrollIntoViewIfNeeded();
      await childContainers[CLICK_INDEX].click();
    } else {
      throw new Error("No child containers found");
    }

    // waiting for changing
    await page.waitForTimeout(1000);

    const newChildContainers = await page.$$("[data-testid=cluster-graph__container]");

    const targetIndexForCheck = CLICK_INDEX + 1;
    const transformPositionForCheck = 10 + targetIndexForCheck * 50 + 220;
    if (newChildContainers.length > targetIndexForCheck) {
      const transformValue = await newChildContainers[targetIndexForCheck].getAttribute("transform");

      if (transformValue !== null) {
        expect(transformValue).toBe(`translate(2, ${transformPositionForCheck})`);
      } else {
        throw new Error("Transform attribute not found");
      }
    } else {
      throw new Error("Not enough child containers found");
    }
  });
});
```
<br/>

## 문제점 발견
> 기존 테스트 코드 실행시 기존 test코드 중 하나인 `has title` 만 정상 작동하였다.<br/>
살펴보니 두번째 테스트 케이스의 selector를 찾는 부분에서 data-testid 값을 찾는 부분에서 문제가 발생하고 있었다.
![image](https://github.com/user-attachments/assets/0e36fa55-b46b-4f9a-b984-4f94b4d58b1b)
view 화면을 띄어 디버깅 해보니 해당 요소가 정의되어 있지 않았다.

## 해결
그래서 기존 코드의 selector를 class로 찾아 container들을 찾도록 수정 하였다.<br/>
그런데 해당 테스트 코드 시나리오는 첫번째 인덱스 cluster를 클릭 후, <br/>
그 다음 인덱스의 cluster를 찾아 transform 속성을 찾는거로 파악 되는데 어떤 시나리오를 생각하고 작성한지 명확하지 않았다.<br/>
따라서, cluster 클릭시 나올 수 있는 다른 테스트를 하나 작성해 보았다.<br/>

## 테스트 코드 작성
```typescript
  test("opens detail container on cluster click", async ({ page }) => {
    await page.waitForSelector(".cluster-graph__container", { state: "attached" });
    const childContainers = await page.$$(".cluster-graph__container");

    if (childContainers.length > CLICK_INDEX) {
      await childContainers[CLICK_INDEX].scrollIntoViewIfNeeded();
      await childContainers[CLICK_INDEX].click();
    } else {
      throw new Error("No child containers found");
    }

    // waiting for changing
    await page.waitForTimeout(10000);

    const detailContainer = await page.waitForSelector(".detail__container");
    expect(detailContainer).toBeTruthy();
  });
```
결과는 `passed`

