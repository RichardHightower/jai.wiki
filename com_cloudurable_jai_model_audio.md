# com.cloudurable.jai.model.audio
![class diagram](./images/com_cloudurable_jai_model_audio.png)
## AudioRequest

The `AudioRequest` class is an abstract class that represents a request for audio transcription. It implements the `Request` interface, and is designed to be extended by specific audio transcription request classes.
## AudioRequestSerializer

The `AudioRequestSerializer` class is a public class that serves as an encoder for constructing a multipart form for an audio transcription request. It allows for the serialization of audio data into the desired format for transcription.
### public static MultipartEntityBuilder buildForm(AudioRequest audioRequest) 
```java
public static MultipartEntityBuilder buildForm(AudioRequest audioRequest) {
    MultipartEntityBuilder form = MultipartEntityBuilder.create().addTextBody("model", audioRequest.getModel());
    // Add prompt if available
    if (audioRequest.getPrompt() != null) {
        form.addTextBody("prompt", audioRequest.getPrompt());
    }
    // Add response format if available
    if (audioRequest.getResponseFormat() != null) {
        form.addTextBody("response_format", audioRequest.getResponseFormat().toString().toLowerCase());
    }
    // Add temperature if not zero
    if (audioRequest.getTemperature() != 0.0) {
        form.addTextBody("temperature", String.valueOf(audioRequest.getTemperature()));
    }
    // Add the audio file as binary body
    form.addBinaryBody("file", audioRequest.getFile(), "application/binary", audioRequest.getFileName());
    return form;
}
```
The `buildForm` method in the `AudioRequestSerializer` class is responsible for creating a multipart form entity based on the provided `AudioRequest` object.

Here is a step-by-step description of what the method does:

1. Create a new `MultipartEntityBuilder` object using the `create()` method.

2. Add a text body parameter called "model" to the form entity. The value is obtained from the `audioRequest.getModel()` method.

3. Check if there is a prompt available in the `audioRequest` object.

4. If a prompt exists, add a text body parameter called "prompt" to the form entity with the value obtained from `audioRequest.getPrompt()` method.

5. Check if a response format is available in the `audioRequest` object.

6. If a response format exists, convert it to lowercase and add a text body parameter called "response_format" to the form entity with the value obtained from `audioRequest.getResponseFormat().toString().toLowerCase()` method.

7. Check if a temperature value is provided and not 0.

8. If a non-zero temperature value is available, add a text body parameter called "temperature" to the form entity with the value obtained from `String.valueOf(audioRequest.getTemperature())` method.

9. Add the audio file as a binary body parameter to the form entity. The binary data is obtained from the `audioRequest.getFile()` method. The content type of the binary body is set to "application/binary", and the filename is obtained from `audioRequest.getFileName()` method.

10. Return the completed form entity.

Overall, the `buildForm` method builds a multipart form entity with various text and binary body parameters based on the provided `AudioRequest` object's properties.
![sequence diagram](./images/com_cloudurable_jai_model_audio_AudioRequestSerializer_buildForm.png)
## AudioResponse

The `AudioResponse` class represents an audio response.
## TranslateRequest

The `TranslateRequest` class is a subclass of `AudioRequest` and is used to represent a translate request for audio processing.
## TranscriptionRequest

The `TranscriptionRequest` class is a subclass of `AudioRequest` and represents a request for audio processing. It is used to request the transcription of audio data for various purposes.
