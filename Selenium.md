
## Chrome에서 특정 페이지로 이동하는 샘플 스크립트
`# -*- coding: utf-8 -*-
import time
import sys
from selenium import webdriver
from selenium.webdriver.chrome.options import Options


# Chrome WebDriver를 이용해 Chrome을 실행합니다.
driver = webdriver.Chrome('D:\AutoTest\chromedriver.exe')

# www.google.com으로 이동합니다.
driver.get("http://127.0.0.1:8003")
time.sleep(2)


continue_link = driver.find_element_by_partial_link_text('export_yk.html')
time.sleep(5)

# 해당 링크를 클릭합니다.
continue_link.click()
time.sleep(5)

# WebDriver를 종료합니다. (브라우저 닫기)
#driver.quit()
`


## Chrome Extension 설치
`# -*- coding: utf-8 -*-
import time
import sys
from selenium import webdriver
from selenium.webdriver.chrome.options import Options


# Chrome WebDriver를 이용해 Chrome을 실행합니다.
opt = webdriver.ChromeOptions()
opt.add_extension('D:/AutoTest/cmjijpmellgcnlaogimdoncdjidacklc.crx')
driver = webdriver.Chrome('D:\AutoTest\chromedriver.exe', options=opt)

# www.google.com으로 이동합니다.
driver.get("http://127.0.0.1:8003")
time.sleep(2)


continue_link = driver.find_element_by_partial_link_text('export_yk.html')
time.sleep(5)

# 해당 링크를 클릭합니다.
continue_link.click()
time.sleep(5)

# WebDriver를 종료합니다. (브라우저 닫기)
#driver.quit()
`

전체 자동화 테스트 스크립트
`# -*- coding: utf-8 -*-
import time
import sys
import os.path
import json

from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.common.exceptions import NoSuchElementException
from selenium.common.exceptions import ElementClickInterceptedException


def CaptureTestCase(webdriver) : 
    print('Testing Image Capture Start')

    try:
        CaptureFile=webdriver.find_element_by_id('StillImageFilePath').get_attribute('value')
        if os.path.isfile(CaptureFile):
            os.remove(CaptureFile)
    except NoSuchElementException:
        print('Failure! : NoSuchElementException - Capture', )
        CaptureFile="test.jpg"
            
    try:
        capure= webdriver.find_element_by_name('Capture')
        capure.click()
        time.sleep(2)
        
        data = json.loads(webdriver.find_element_by_id('message').text) 
    #    print (data["status"])
       
        if data["status"]=='success':
           if os.path.isfile(CaptureFile):
              print('Success Capture! :-)')
           else:
              print('Failure Save Capture File : ', CaptureFile)
        else:
            print('Fail Capture! => Response : ', data["status"])
    except NoSuchElementException:
        print('Failure! : NoSuchElementException - Capture', )
    print('Testing Image Capture End')
    
    
def ExportTestCase(webdriver) : 
    print('Testing Image Export Video Start')

    try:
        ExportVideoFile=webdriver.find_element_by_id('VideoFilePath').get_attribute('value')
        if os.path.isfile(ExportVideoFile):
            os.remove(ExportVideoFile)
    except NoSuchElementException:
        print('Failure! : NoSuchElementException - VideoFilePath', )
        ExportVideoFile="test.mov"
        
    try:
#Export 시작 시간 설정
        startTime= webdriver.find_element_by_name('Start')
        startTime.click()
        time.sleep(5)
#Export 시작 시간 Response code 확인        
        startTimeRes = json.loads(webdriver.find_element_by_id('message').text) 
        if startTimeRes["action"]=='backup_start_video' and startTimeRes["status"]=='success':
#Export 종료 시간 설정        
            endTime= webdriver.find_element_by_name('END')
            endTime.click()
            time.sleep(5)
#Export 종료 시간 Response code 확인        
            endTimeRes = json.loads(webdriver.find_element_by_id('message').text)
            if endTimeRes["action"]=='backup_end_video' and endTimeRes["status"]=='success':
                if os.path.isfile(ExportVideoFile):
                    print('Success Export Video! :-)')
                else:
                    print('Failure Save Video File : ', ExportVideoFile)
            else:
               print('Failure Set Export EndTime ')
               print('Fail Export Video! => Response : ', endTimeRes["status"])
        else:
            print('Failure Set Export StartTime ')   
            print('Fail Export Video! => Response : ', startTimeRes["status"])
            
    except NoSuchElementException:
        print('Failure! : NoSuchElementException - END')
    print('Testing Export Video End')
    
    
def LinkToExportPage(webdriver):
    print('Link Export Page Test Start')
    
    try:
        continue_link = webdriver.find_element_by_partial_link_text('export_yk.html')
        time.sleep(5)
        
        # 해당 링크를 클릭합니다.
        try:
            continue_link.click()
            time.sleep(5)
        except ElementClickInterceptedException:
            print('FAIL: Can not link to export_yk.html Page ')
            print('Link Export Page Test End')
            return
    except NoSuchElementException:
        print('FAIL: NoSuchElementException (export_yk.html)')
        print('Link Export Page Test End')
        return
    
    print('PASS: NoSuchElementException (export_yk.html)')    
    print('Link Export Page Test End')
    
    
def Capture_Export_TestSuit_Main():   
    # Chrome WebDriver를 이용해 Chrome을 실행합니다.
    opt = webdriver.ChromeOptions()
    opt.add_extension('D:/AutoTest/cmjijpmellgcnlaogimdoncdjidacklc.crx')
    driver = webdriver.Chrome('D:\AutoTest\chromedriver.exe', options=opt)

    # www.google.com으로 이동합니다.
    print('Link CKC Test WebSite')
    driver.get("http://127.0.0.1:8003")
    time.sleep(2)
    
    LinkToExportPage(driver)
    CaptureTestCase(driver)
    ExportTestCase(driver)

    driver.quit()


Capture_Export_TestSuit_Main()`


