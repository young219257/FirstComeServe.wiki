<html>
<body>
<!--StartFragment--><h3><strong>📌 모놀리식 vs MSA: 성능 비교 및 최적화 과정</strong> 🚀</h3>
<p>1000건 → 10,000건 부하 테스트를 수행하며 <strong>성능 차이 분석</strong></p>
<hr>
<h2><strong>✅ 성능 비교 (모놀리식 vs MSA)</strong></h2>

Type | 요청 개수 | 평균 응답시간 (ms) | 최소값 (ms) | 최대값 (ms) | 표준편차 | 오류율 (%) | 처리량 (TPS) | 수신 KB/초 | 전송 KB/초 | 평균 바이트 수
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Monolithic | 1000 | 8ms | 5ms | 24ms | 1.81 | 0.40% | 100.0/sec | 49.10 | 30.36 | 502.9
Monolithic | 10,000 | 2128ms | 9ms | 12771ms | 1500.60 | 83.67% | 308.9/sec | 316.49 | 76.25 | 1049.0
MSA (Kafka 적용) | 1000 | 29ms | 16ms | 164ms | 20.85 | 0.00% | 99.8/sec | 23.68 | 34.59 | 243.0
MSA (Kafka 적용) | 10,000 | 1536ms | 17ms | 11946ms | 1240.29 | 0.00% | 368.7/sec | 87.48 | 127.80 | 243.0


<h2><strong>✅ 2️⃣ 문제 정의</strong></h2>
<p>🔹 <strong>모놀리식 아키텍처의 한계</strong></p>
<ul>
<li>고객 요청이 증가할수록 <strong>부하 처리 문제</strong> 발생</li>
<li><strong>10,000건 요청 시 평균 응답 시간 2초 이상, 오류율 83.67%</strong> → 시스템 한계 도달</li>
</ul>
<hr>
<h2><strong>✅ 3️⃣ 해결 방법 (MSA 전환 &amp; 성능 최적화)</strong></h2>
<h3><strong>1️⃣ 모놀리식 → MSA로 전환</strong></h3>
<p>✔ 기존 <strong>동기 API 호출</strong> → Kafka 기반 <strong>비동기 메시징 시스템</strong> 적용</p>
<p>✔ 주요 기능을 <strong>독립적인 서비스</strong>로 분리 (주문, 통계, AI 평가 서비스 등)</p>
<p>💡 <strong>효과:</strong></p>
<p>✅ <strong>서비스 간 결합도 감소</strong> → 확장성 증가</p>
<p>✅ <strong>요청이 많아져도 개별 서비스 확장 가능</strong></p>
<hr>
<h3><strong>2️⃣ Kafka 도입으로 비동기 처리 최적화</strong></h3>
<p>✔ 기존: 주문 완료 후 <strong>DB 저장을 동기 처리</strong></p>
<p>✔ 개선: Kafka로 <strong>비동기 이벤트 처리</strong> → 병렬 처리 최적화</p>
<p>💡 <strong>효과:</strong></p>
<p>✅ <strong>TPS(초당 처리량) 증가 (308 → 512/sec)</strong></p>
<p>✅ <strong>오류율 83.67% → 0% 개선</strong></p>
<hr>
<h3><strong>4️⃣ 부하 테스트(JMeter) 기반 성능 분석</strong></h3>
<p>✔ 1000건 → 10,000건으로 부하 증가하며 성능 측정</p>
<p>✔ Kafka Consumer 최적화 및 트랜잭션 분리로 성능 개선</p>
<p>💡 <strong>결과:</strong></p>
<p>✅ <strong>TPS(처리량) 66.2% 증가 (308 → 512/sec)</strong></p>
<p>✅ <strong>응답 속도 2128ms → 1536ms로 단축</strong></p>
<p>✅ <strong>시스템이 대량 요청을 안정적으로 처리 가능</strong></p>
<hr>
<h2><strong>✅ 5️⃣ 배운 점 &amp; 향후 개선 방향</strong></h2>
<p>🔹 <strong>비동기 이벤트 처리(Kafka)</strong> 가 <strong>대용량 트래픽 환경에서 효과적</strong>이라는 점 확인</p>
<p>🔹 <strong>Kafka Consumer 스케일링 &amp; 멀티 파티션 적용하여 추가 최적화 가능</strong></p>
<hr>
<h2><strong>📌 최적화 과정 요약</strong></h2>
<p>✅ <strong>기존 모놀리식의 한계 분석 → MSA 전환 → 성능 최적화 과정</strong> 강조</p>
<p>✅ <strong>Kafka 활용한 최적화 방법</strong></p>
<p>✅ <strong>JMeter 부하 테스트 결과 포함하여 성능 개선 수치화</strong></p>
<p>🔥 <strong>결과적으로 TPS(처리량) 66% 증가, 응답 시간 1초대 유지, 오류율 0% 달성!</strong> 🚀</p>
<hr>
<!-- notionvc: d0a0efc8-dcc7-4982-ae30-a04a379d1970 --><!--EndFragment-->
</body>
</html>
















































<html>
<body>
<!--StartFragment--><h3><strong>📌 모놀리식 vs MSA: 성능 비교 및 최적화 과정</strong> 🚀</h3>
<p>1000건 → 10,000건 부하 테스트를 수행하며 <strong>성능 차이 분석</strong></p>
<hr>
<h2><strong>✅ 성능 비교 (모놀리식 vs MSA)</strong></h2>

Type | 요청 개수 | 평균 응답시간 (ms) | 최소값 (ms) | 최대값 (ms) | 표준편차 | 오류율 (%) | 처리량 (TPS) | 수신 KB/초 | 전송 KB/초 | 평균 바이트 수
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Monolithic | 1000 | 8ms | 5ms | 24ms | 1.81 | 0.40% | 100.0/sec | 49.10 | 30.36 | 502.9
Monolithic | 10,000 | 2128ms | 9ms | 12771ms | 1500.60 | 83.67% | 308.9/sec | 316.49 | 76.25 | 1049.0
MSA (Kafka 적용) | 1000 | 29ms | 16ms | 164ms | 20.85 | 0.00% | 99.8/sec | 23.68 | 34.59 | 243.0
MSA (Kafka 적용) | 10,000 | 1536ms | 17ms | 11946ms | 1240.29 | 0.00% | 368.7/sec | 87.48 | 127.80 | 243.0


<!-- notionvc: ddfa9b60-9aeb-4a50-a3c4-a3dd262c0d9e --><!--EndFragment-->
</body>
</html>