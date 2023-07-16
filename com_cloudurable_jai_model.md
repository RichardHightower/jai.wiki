# com.cloudurable.jai.model
![class diagram](./images/com_cloudurable_jai_model.png)
## SecretHolder

The `SecretHolder` class is a software component that is used to store and manage a secret value. It internally stores the secret value as a character array, ensuring that the value remains secure.
## ClientSuccessResponse

The `ClientSuccessResponse` class is a public implementation of the `ClientResponse` interface. It represents a successful response from the client and contains information such as the request, response, status code, and status message. The class is parameterized by the types `Q` for the request and `A` for the response.
## ClientErrorResponse

The `ClientErrorResponse<Q, A>` class represents a client error response. It contains a request and an exception. The generic type parameters `<Q>` and `<A>` represent the type of the request and the type of the response, respectively.
## Usage

The `Usage` class represents the usage statistics for a chat conversation.
