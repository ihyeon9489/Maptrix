package kr.or.ddit.common.log;

import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface LogEvent {
    String eventType() default "ACTION";
    String feature()   default "OTHER";

    // ▼ 추가 옵션 (없어도 동작, 있으면 더 유연)
    boolean captureParams() default true;   // 파라미터 JSON 캡처 여부
    boolean captureResultSize() default true; // 반환값이 Collection일 때 size 기록
    boolean skipIfAnon() default false;     // 비로그인(ANON)인 경우 로깅 생략
    double  sampleRate() default 1.0;       // 0.0~1.0 (CALL 같은 곳에 유용)
}