### useMeterReplacement110Store (소-노후)
### useMeterReplacement120Store (소-민원)
### useMeterReplacement210Store (대-노후)
### useMeterReplacement220Store (대-민원)
### useMeterReplacement230Store (소-무전표)

### useMeterReplacementStore (계량기 교체에서 사용되는 각종 변수)
   - list
   - tabLength
   - filter : 전체, 점검완료, 미완료
   - tabIndex : 전체, 미교체, 교체불가
   - mtrNum : 선택된 mtrNum
   - type : '110'

### useMeterReplacement.jsx (위 변수를 수정하는 함수)
   - getList() // type  에 따른 원본데이터
   - setList() // 원본데이터 셋
   - getItem()
   - save() // 저장
   - onReceive() // 실시간 수신
   - codeList(codeId) // 공통코드
   - codeToText(codeId, code) // 공통코드
   - mtrModelList() // 모델
   - modelToText(code) // 모델

### useCode
   - const CODE = useCode()
   - CODE.location('json').codeId('BARGBN')
   - CODE.location('init').type('commonCode').codeId('C31076')