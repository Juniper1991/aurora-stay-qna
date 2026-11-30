# aurora-stay-qna
Aurora RAG
docker buildx build --load --progress=plain -t aurora-backend .
docker buildx build --load --progress=plain -t aurora-frontend .
docker images
docker run --name backend --network host -e OPENAI_API_KEY="$OPENAI_API_KEY" -e OPENAI_BASE_URL="$OPENAI_BASE_URL" aurora-backend
docker run -d --name frontend --network host aurora-frontend

