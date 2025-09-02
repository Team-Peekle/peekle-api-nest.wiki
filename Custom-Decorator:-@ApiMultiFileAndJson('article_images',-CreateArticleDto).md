예시 코드입니다.

article image upload 상황을 예시로 들었습니다.

```ts
  @Post('article')
  @ApiMultiFileAndJson('article_images', CreateArticleDto)
  @ApiOperation({ summary: '게시글 작성' })
  @ApiCreatedResponse({ description: '게시글 생성 성공', type: CreateArticleDto })
  @UseInterceptors(FilesInterceptor('article_images'))
  @ResponseMessage('게시글이 생성되었습니다.')
  @Public()
  async createArticle(
    @UploadedFiles() files: Express.Multer.File[], // form-data 에서 article_images는 이미지 파일들
    @FormDataJson('data', ParseJsonPipe) data: CreateArticleDto, // form-data 에서 data는 내용 부분 (이미지 제외한 나머지)
    @Req() req,
  ) {
    // this.logger.log(LOG_LEVELS.VERBOSE, 'RUNNED', typeof data);
    // const userId = req.user.id;
    const userId = 1n; // TODO: 임시로 1번 유저로 고정, JWT 인증 도입 후 수정 필요

    return await this.communityService.createArticle(data, files, userId);
  }
```

아래 코드는 구현입니다.

```ts
import { applyDecorators } from '@nestjs/common';
import { ApiBody, ApiConsumes } from '@nestjs/swagger';
import { getSchemaPath } from '@nestjs/swagger';

/**
 * Swagger에서 여러 파일(배열)과 JSON 형태의 DTO를 함께 받기 위한 커스텀 데코레이터
 * @param fileField - FormData에서 파일을 담는 필드 이름 (예: 'images')
 * @param dto - 참조할 DTO 클래스
 * @param dtoField - FormData에서 JSON 문자열을 담는 필드 이름 (예: 'data')
 */
export function ApiMultiFileAndJson(fileField: string, dto: any, dtoField: string = 'data') {
  return applyDecorators(
    ApiConsumes('multipart/form-data'),
    ApiBody({
      schema: {
        type: 'object',
        properties: {
          [fileField]: {
            // 동적으로 파일 필드 이름 설정
            type: 'array',
            items: {
              type: 'string',
              format: 'binary',
            },
            description: `업로드할 파일들 (${fileField})`,
          },
          [dtoField]: {
            // 동적으로 DTO 필드 이름 설정
            $ref: getSchemaPath(dto),
            description: `데이터 (${dtoField}, JSON 문자열)`,
          },
        },
      },
    }),
  );
}
```

Swagger에서 `multipart/form-data`를 처리하기 위해서 만든 Decorator입니다. 
코드 가독성을 위해서 추상화해서 분리 하였습니다.

