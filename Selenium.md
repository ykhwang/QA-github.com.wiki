`
coding: utf-8
import time
import sys
from selenium import webdriver
from selenium.webdriver.chrome.options import Options


Chrome WebDriver를 이용해 Chrome을 실행합니다.
driver = webdriver.Chrome('D:\AutoTest\chromedriver.exe')

www.google.com으로 이동합니다.
driver.get("http://127.0.0.1:8003")
time.sleep(2)


continue_link = driver.find_element_by_partial_link_text('export_yk.html')
time.sleep(5)

해당 링크를 클릭합니다.
continue_link.click()
time.sleep(5)

WebDriver를 종료합니다. (브라우저 닫기)
driver.quit()

`