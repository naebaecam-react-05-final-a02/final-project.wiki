## 🔒 회원가입 & 로그인 

**회원가입 & 로그인**기능은 사용자가 서비스에 가입하고 접근할 수 있도록 하는 핵심 기능입니다.<br/>
사용자 경험을 최적화하기 위해 퍼널 구조를 채택하고 다양한 로그인 방식를 제공합니다.

### ⚙ 기능

1. **회원가입**
   - 단계별 정보 입력: 이메일, 비밀번호, 닉네임, 신체 정보 순으로 입력
   - 실시간 이메일, 닉네임 중복 확인: 디바운싱 처리로 서버 부하 최소화
   - 선택적 신체 정보 입력: 키, 몸무게 정보 제공 옵션
   - 회원가입 완료 후 튜토리얼: 사이트 사용법 프리뷰 슬라이드 제공

2. **다양한 로그인 방식**
   - 이메일/비밀번호 로그인
   - 소셜 로그인 (구글, 카카오)
   - 1달 로그인 유지 기능

3. **비밀번호 재설정**
   - 이메일 인증을 통한 비밀번호 재설정 프로세스
   - 3분 제한 시간 내 인증 코드 입력
   - 새 비밀번호 설정 및 확인

### 💻 Code

<details>
<summary>회원가입 퍼널 구현</summary>

```typescript
const SignUpForm = () => {
  const [currentStep, setCurrentStep] = useState('essentialInfo');
  const [formState, setFormState] = useState<FormState>(initialFormState);

  const handleNext = async () => {
    if (currentStep === 'essentialInfo') {
      // 이메일, 비밀번호 유효성 검사 및 중복 확인
    } else if (currentStep === 'nicknameInfo') {
      // 닉네임 유효성 검사 및 중복 확인
    } else if (currentStep === 'physicalInfo') {
      // 신체 정보 입력 (선택사항)
    }
    // 다음 단계로 이동
  };

  return (
    <form onSubmit={handleSubmit}>
      {currentStep === 'essentialInfo' && <EssentialInfoForm />}
      {currentStep === 'nicknameInfo' && <NicknameForm />}
      {currentStep === 'physicalInfo' && <PhysicalInfoForm />}
      <Button onClick={handleNext}>다음</Button>
    </form>
  );
};
```

</details>

<details>
<summary>로그인 구현</summary>

```typescript
const LoginForm = () => {
  const { formData, setFormData, errors, handleChange } = useLoginForm();
  const { mutate: signIn } = useSignIn();

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    signIn(formData, {
      onSuccess: () => {
        router.push('/');
      },
      onError: (error) => {
        setErrors({ form: '로그인에 실패했습니다. 다시 시도해 주세요.' });
      },
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <EmailField value={formData.email} onChange={handleChange} error={errors.email} />
      <PasswordField value={formData.password} onChange={handleChange} error={errors.password} />
      <LoginOptions keepLoggedIn={formData.keepLoggedIn} onKeepLoggedInChange={handleKeepLoggedInChange} />
      <Button type="submit">로그인</Button>
    </form>
  );
};
```
</details>
<details>
<summary>비밀번호 재설정 프로세스</summary>

```typescript
const ResetPasswordProcess = () => {
  const [step, setStep] = useState<'request' | 'reset'>('request');
  const [email, setEmail] = useState('');

  const handleRequestSuccess = (email: string) => {
    setEmail(email);
    setStep('reset');
  };

  return (
    <div>
      {step === 'request' && <RequestResetForm onSuccess={handleRequestSuccess} />}
      {step === 'reset' && <ResetPasswordForm email={email} />}
    </div>
  );
};
```
</details>

### 📷 View

<details>
<summary>로그인 페이지</summary>
<img src="https://github.com/user-attachments/assets/76977f74-3d01-468a-a960-de02f781c870" />
</details>

<details>
<summary>회원가입 페이지</summary>
<img src="https://github.com/user-attachments/assets/df84bcc0-f9a5-4ffd-a72f-7db06778b517" />
<img src="https://github.com/user-attachments/assets/f421ca4a-f12b-40b7-b5ff-b4884442ecf1" />
</details>



<details>
<summary>비밀번호 재설정 페이지</summary>
<img src="https://github.com/user-attachments/assets/fa744e16-561e-4129-8295-4b7043eee6dc" />
<img src="https://github.com/user-attachments/assets/9a6d7cab-7206-42ec-beab-27951a3a1062" />
</details>
