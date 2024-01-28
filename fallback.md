## fallback

- 옵션에 따라 브라우제에게 제공할 정적페이지의 종류를 선택하는 옵션입니다.


## 옵션 특징
- false : build시에 SSG(정적 페이지)를 생성하며, 생성되지 않은 요청에대해서는 404 페이지를 반환합니다.
- blocking : build시에 SSG를 생성하며, 존재하지 않는 SSG에 대한 요청에대해선 즉각적으로 SSR방식으로 페이지를 제공합니다.
- ture : blocking와 결과는 동일하지만, props의 데이터 사용에 대해 계산한 이후 없이 먼저 HTML문서를 제공합니다
 이후 props를 전달하여 렌더링하는 특징이 있습니다.


ex) false 사용예시
```js
export const getStaticPaths = async () => {
  return {
    paths: [{ params: { code: "ABW" } }, { params: { code: "KOR" } }],
    fallback: true,
  };
};

export const getStaticProps = async (context) => {
  const { code } = context.params;

  let country = null;
  if (code) {
    country = await fetchCountry(code);
  }

  return {
    props: { country },
  };
};

```


export default function PostDetail() {
  return <div>...</div>;
}
 
export const getStaticPaths = async () => {
  return {
    paths: [{ params: { id: "1" } }],
    fallback: ___?,
  };
};
 
export const getStaticProps = async (context) => {
  const { id } = context.params;
  return {...}
};
이번에는 "~/post/9123" 같은 경로의 요청(사전에 생성되지 않은 페이지)이 들어오면 SSR 방식으로 즉각적으로 페이지를 생성해 반환하고자 합니다.

이때 getStaticPaths의 fallback 옵션으로 무엇을 설정해야 할까요?