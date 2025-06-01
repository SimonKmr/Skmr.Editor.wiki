## Functions
The Constructor takes the width, height and Framerate. They are used to create a context for the encoder.

SendFrame expects a Frame in the yCbCr or RGB format, which is given to the encoder.

Flush signals the encoder, that no more data is coming.

ReceiveFrame returns the state of the encoder. If the encoder was able to produce an encoded frame, it returns it as a byte arrays in the parameters.

## Samples
```csharp
public void EncodingWithRav1e()
{
    var outp = File.Open("out_file.ivf", FileMode.Create);

    IVideoEncoder rav1e = new Rav1e(width, height);
    Image<RGB>? frame = null;

    //Read Frames
    foreach(Image<RGB>? frame in getFrames())
    {
        //Encode Frames
        rav1e.SendFrame(frame);

        //Get Finished Frames
        var status = rav1e.ReceiveFrame(out byte[]? data);

        //If a frame is ready, write it to the file
        if (status == EncoderState.Success && data != null)
        {
            outp.Write(data, 0, data.Length);
        }
    }

    //No more new Frames
    rav1e.Flush();

    //Get Remaining Frames
    while (true)
    {
        var status = rav1e.ReceiveFrame(out byte[]? data);

        if (status == EncoderState.Ended) break;
        if (status == EncoderState.Success && data != null)
        {
            outp.Write(data, 0, data.Length);
        }
    }
}
```